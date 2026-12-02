# Código de referencia del sensor y servidor

Fuentes saneadas para lectura. Consultá README.md para compatibilidad y configuración. El ZIP del portafolio conserva la estructura de carpetas e incluye el esquemático.

## firmware/sketch_sensor/http_complete.h

```cpp
#pragma once
#include <stddef.h>
#include <string.h>
// Only finish a fixed-length response after all bytes have arrived.
// Unknown framing falls back to the existing disconnect/timeout handling.
inline bool httpResponseComplete(const char* s, size_t n) {
  const char* end=strstr(s,"\r\n\r\n");
  if(!end)return false;
  const char* line=strstr(s,"\r\n");
  if(!line)return false;
  line+=2;bool found=false;size_t length=0;
  while(line<end){
    const char* next=strstr(line,"\r\n");if(!next)return false;
    const char* colon=(const char*)memchr(line,':',next-line);
    if(colon){
      size_t count=colon-line;char name[32]={0};
      if(count<sizeof(name))for(size_t i=0;i<count;i++)name[i]=(line[i]>='A'&&line[i]<='Z')?line[i]+32:line[i];
      if(strcmp(name,"transfer-encoding")==0)return false;
      if(strcmp(name,"content-length")==0){
        if(found)return false;
        const char* p=colon+1;while(p<next&&(*p==' '||*p=='\t'))p++;
        if(p==next||*p<'0'||*p>'9')return false;
        while(p<next&&*p>='0'&&*p<='9'){length=length*10+(*p++-'0');if(length>4096)return false;}
        while(p<next&&(*p==' '||*p=='\t'))p++;
        if(p!=next)return false;found=true;
      }
    }
    line=next+2;
  }
  size_t header=(end-s)+4;
  return found&&n>=header&&n-header>=length;
}

```

## firmware/sketch_sensor/sketch_sensor.ino

```cpp
#include <ESP8266WiFi.h>
#include <DNSServer.h>
#include <ESP8266WebServer.h>
#include <WiFiManager.h>  // https://github.com/tzapu/WiFiManager
#include <EEPROM.h>
#include <Adafruit_MAX31865.h>
#include <ESPAsyncTCP.h>
#include "http_complete.h"
#include <Adafruit_SPIDevice.h>
#include <Adafruit_ADS1X15.h>
#include <LiquidCrystal_PCF8574.h>
#include <Wire.h>
#include <DallasTemperature.h>
#include <OneWire.h>
#include <time.h>
#include <sys/time.h>
extern "C" {
#include <user_interface.h>
}
// ===== CONFIGURACIÓN =====
#define DOUBLE_RESET_TIME 5000  // ms entre dos resets
#define FLAG_ADDR 0             // Dirección EEPROM para flag
#define ZERO_ADDR 4
#define MAX_CS 15       // GPIO15 = D8 en NodeMCU
#define RREF 430.0      // Resistencia de referencia (ohm)
#define RTD_TYPE PT100  // Tipo de sensor
#define RL 2
#define BZ 16
#define NUM_MUESTRAS 1


// Frecuencias configurables aqui, no desde el servidor.
const unsigned long PERIODO_PRESION = 100; // ms: 100 = 10 muestras/segundo
const unsigned long PERIODO_TEMPERATURA = 1000; // interna, gobierna el rele
const unsigned long PERIODO_TEMP_EXTERNA = 2000;
const unsigned long DS_ESPERA_MIN = 800, DS_TIMEOUT = 1200;
const uint8_t DS_MAX_INTENTOS = 3;
const unsigned long PERIODO_ENVIO = 500; // hasta cinco muestras por envio, adquisicion a 10 Hz
static_assert(PERIODO_PRESION >= 20, "Revisar adquisicion para intervalos menores a 20 ms");
const unsigned long PERIODO_CONTROL = 5000;
const unsigned long PERIODO_RESUMEN = 1000; // CSV original: una fila/segundo
const char CREDENCIAL[] = "CONFIGURAR_TOKEN_DEL_DISPOSITIVO";

const float umbralTemp = 70.0; // temperatura límite aquí
bool activadoPermanente = false; 

unsigned long tControl = 0;


LiquidCrystal_PCF8574 lcd(0x27);  // Dirección I2C más común (0x27 o 0x3F)
Adafruit_ADS1115 ads;             /* Use this for the 16-bit version */
Adafruit_MAX31865 sensorMAX = Adafruit_MAX31865(MAX_CS);
Adafruit_SPIDevice maxSPI(MAX_CS, 1000000, SPI_BITORDER_MSBFIRST, SPI_MODE1);
// variables de presion
const float PRESION_MAX = 250.0;
const float VOLTAJE_MIN = 0.6;  //@4mA
const float VOLTAJE_MAX = 3.0;  //@20mA

// peso del arduino nano
float pesoNano = NAN;
float tempDS = NAN;

int16_t adc0;
float tempFiltrada = NAN;
float presFiltrada = NAN;

// parámetros de filtro
const float ALPHA_TEMP = 0.4;  // suavizado medio
const float ALPHA_PRES = 0.4;



// frilto de media

float presionMuestras[NUM_MUESTRAS] = { 0 };
int indiceMuestra = 0;

// IP de tu servidor local
const char* serverName = "servidor.example";


String mode = "TEMP";  // modo por defecto

float ajusteCero = 0.0;  //  Ajuste de cero

OneWire oneWire(BZ);
DallasTemperature sensors(&oneWire);
DeviceAddress direccionDS;
bool direccionDSValida=false;

// ==========================================================
void setup() {
  Serial.begin(115200);
  sensors.begin();
  sensors.setResolution(12);
  sensors.setWaitForConversion(false);
  direccionDSValida=sensors.getAddress(direccionDS,0) && direccionDS[0]==0x28;
  Serial.setTimeout(10);
  // lcd.init();
  //pinMode(BZ, OUTPUT);
  //digitalWrite(BZ, HIGH);
  pinMode(RL, OUTPUT);
  digitalWrite(RL, LOW);
  delay(1000);
  //digitalWrite(BZ, LOW);

  Wire.begin(4, 5);  // SDA, SCL
  delay(100);
  lcd.begin(16, 2);       // LCD de 16x2
  lcd.setBacklight(255);  // Encender luz de fondo

  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("INICIANDO...");

  lcd.setCursor(0, 1);
  lcd.print("UIDET IEA");
  delay(1000);  // Delay important

  // 3. Inicializar ADS1115
  //Serial.println("Iniciando ADS1115...");
  if (!ads.begin()) {
    // Serial.println("Fallo ADS1115!");
    lcd.clear();
    lcd.print("Error ADS1115");
    while (1) delay(100);
  }
  ads.setGain(GAIN_ONE);
  ads.setDataRate(RATE_ADS1115_128SPS);
  // Serial.println("ADS1115 OK");

  //Serial.println("\nIniciando sensor MAX31865...");
  sensorMAX.begin(MAX31865_2WIRE);
  maxSPI.begin();
  // Serial.println("Listo. Leyendo temperatura...");


  //Serial.println("\n\nIniciando...");

  EEPROM.begin(16);  //en vez de 4, algo más grande (16 bytes alcanza)
  byte flag = EEPROM.read(FLAG_ADDR);

  if (flag == 0xAA) {
    // Serial.println("🟡 Doble reset detectado → modo configuración Wi-Fi");
    EEPROM.write(FLAG_ADDR, 0x00);
    EEPROM.commit();
    startConfigPortal();
  } else {
    EEPROM.write(FLAG_ADDR, 0xAA);
    EEPROM.commit();
    delay(DOUBLE_RESET_TIME);
    EEPROM.write(FLAG_ADDR, 0x00);
    EEPROM.commit();
    startNormalMode();
  }
  //    establecerCero(); // Llama a la función para ajustar el cero
  ajusteCero = leerAjusteCeroEEPROM();
    configTime(-3 * 3600, 0, "pool.ntp.org", "time.nist.gov");  // Argentina UTC-3

  Serial.println("Sincronizando hora...");
  time_t now = time(nullptr);

  while (now < 1000000000) {
    delay(500);
    Serial.print(".");
    now = time(nullptr);
  }
  Serial.println("\nHora sincronizada.");
  iniciarAdquisicion();
}


void establecerCero() {
  adc0 = ads.readADC_Differential_0_3();
  float Volt_leido = adc0 * (4.096 / 32768);
  float presionActual = ((Volt_leido - VOLTAJE_MIN) / (VOLTAJE_MAX - VOLTAJE_MIN)) * PRESION_MAX;
  ajusteCero = presionActual;
  guardarAjusteCeroEEPROM(ajusteCero);  // <<--- guardar en EEPROM
                                        // Serial.println("Ajuste de cero configurado: " + String(ajusteCero));
}

void guardarAjusteCeroEEPROM(float valor) {
  EEPROM.put(ZERO_ADDR, valor);  // guarda el float en ZERO_ADDR
  EEPROM.commit();
}

float leerAjusteCeroEEPROM() {
  float valor;
  EEPROM.get(ZERO_ADDR, valor);

  // por si la EEPROM está "sucia"
  if (isnan(valor) || valor < -PRESION_MAX || valor > PRESION_MAX) {
    valor = 0.0;
  }

  return valor;
}


float calcularMediaMovil(float nuevaMuestra) {

  presionMuestras[indiceMuestra] = nuevaMuestra;       // nueva muestra
  indiceMuestra = (indiceMuestra + 1) % NUM_MUESTRAS;  // Mover al siguiente índice

  float suma = 0;
  for (int i = 0; i < NUM_MUESTRAS; i++) {
    suma += presionMuestras[i];  // Sumar todas las muestras
  }
  return suma / NUM_MUESTRAS;  // Retornar media
}

float filtrarEMA(float muestra, float valorPrevio, float alpha) {
  if (isnan(valorPrevio)) {
    // Primera vez: inicializar con la propia medida
    return muestra;
  }
  return valorPrevio + alpha * (muestra - valorPrevio);
}

// ==========================================================
// Portal WiFiManager para configurar SSID y password
void startConfigPortal() {
  WiFiManager wm;
  // Configurar timeout más corto para no bloquear tanto el LCD
  wm.setConfigPortalTimeout(180);
  wm.setConnectTimeout(30);

  wm.setDebugOutput(true);
  const char* apName = "ESP8266-Setup";

  if (!wm.startConfigPortal(apName)) {
    //  Serial.println("❌ No se pudo configurar. Reiniciando...");
    delay(3000);
    ESP.restart();
  }

  // Serial.println("✅ Nueva configuración guardada. Reiniciando...");
  delay(2000);
  ESP.restart();
}

// ==========================================================
// Conexión normal (usa la red guardada)
void startNormalMode() {
  WiFiManager wm;
  // Configurar timeout
  wm.setConnectTimeout(30);
  if (!wm.autoConnect("ESP8266-Setup")) {
    // Serial.println("❌ No se pudo conectar. Reiniciando...");
    delay(3000);
    ESP.restart();
  }
  delay(2000);

  // Serial.println("✅ Conectado a Wi-Fi");
  // Serial.print("SSID: ");
  // Serial.println(WiFi.SSID());
  // Serial.print("IP local: ");
  // Serial.println(WiFi.localIP());
}

// ==========================================================

// Cola RAM: 200 muestras, unos 20 s a 10 Hz. No persiste al apagar.
// pressure_sync.php guarda el CSV original a 1 Hz y presion_10hz.csv a 10 Hz.
// T1/T2/peso son el ultimo valor disponible. Tiempo de adquisicion, no de recepcion.
// Reloj NTP en milisegundos; relojMs permite evaluar intervalos aunque NTP corrija la hora.
struct Muestra { uint64_t tiempoMs; uint32_t secuencia, relojMs; float presion, presionSinFiltro, t1, t2, peso; bool resumen; };
const uint16_t CAPACIDAD = 200;
const uint16_t MAX_LOTE = 5; // peticion pequena enviada de una vez
Muestra cola[CAPACIDAD];
uint16_t cabeza=0, cantidad=0, enLote=0;
unsigned long proximaPresion=0, proximaTemperatura=0, proximoEnvio=0, proximoControl=0;
unsigned long inicioMAX=0, inicioDS=0, inicioRed=0, proximoResumen=0;
uint32_t secuencia=0;
char arranque[33];
uint32_t perdidasCola=0, plazosPerdidos=0;
uint8_t faseMAX=0, tipoRed=0, siguienteControl=0;
bool redActiva=false, redTerminada=false;
uint8_t faseDS=0, intentosDS=0;
unsigned long proximaDS=0, revisionDS=0, proximoLCD=0;
uint32_t erroresDS=0;
AsyncClient red;
String peticion, respuesta;
size_t bytesEnviados=0;
size_t bytesConfirmadosTCP=0;
bool salidaPendiente=false;
const size_t MAX_PETICION=1400;

void continuarEscritura() {
  if (!red.connected()) return;
  // Una sola insercion: nunca reenviar bytes ya aceptados por tcp_write.
  if (salidaPendiente) {
    if(red.send())salidaPendiente=false;
    return;
  }
  if(bytesEnviados || !red.canSend())return;
  if(peticion.length()>MAX_PETICION){
    Serial.printf("Peticion demasiado grande: %u bytes; lote conservado\n",(unsigned)peticion.length());
    red.close(true);redTerminada=true;return;
  }
  if(red.space()<peticion.length())return;
  bytesEnviados=red.add(peticion.c_str(),peticion.length(),ASYNC_WRITE_FLAG_COPY);
  if(bytesEnviados!=peticion.length()){
    if(bytesEnviados){red.close(true);redTerminada=true;}
    return;
  }
  salidaPendiente=!red.send();
}

void iniciarAdquisicion() {
  Serial.println("TGN envio v2: 10 Hz, lotes de hasta 5 muestras");
  respuesta.reserve(2048); peticion.reserve(1400);
  uint32_t azar[4];os_get_random((unsigned char*)azar,sizeof(azar));
  snprintf(arranque,sizeof(arranque),"%08lx%08lx%08lx%08lx",(unsigned long)azar[0],(unsigned long)azar[1],(unsigned long)azar[2],(unsigned long)azar[3]);
  proximoResumen=millis()+PERIODO_RESUMEN;
  red.onConnect([](void*,AsyncClient* c){c->setNoDelay(true);});
  red.onAck([](void*,AsyncClient*,size_t n,uint32_t){bytesConfirmadosTCP+=n;});
  red.onData([](void*,AsyncClient* c,void* datos,size_t n){
    if(respuesta.length()+n>4096){c->close(true);redTerminada=true;return;}
    respuesta.concat((const char*)datos,n);
  });
  red.onDisconnect([](void*,AsyncClient*){redTerminada=true;});
  red.onError([](void*,AsyncClient*,int8_t){redTerminada=true;});
  WiFi.setAutoReconnect(true);
  proximaPresion=millis()+PERIODO_PRESION;
  proximaTemperatura=millis(); proximoEnvio=millis()+PERIODO_ENVIO;
  proximoControl=millis()+PERIODO_CONTROL;
}

void medirPresion() {
  struct timeval tv;gettimeofday(&tv,nullptr);
  uint32_t instante=millis();
  adc0=ads.readADC_Differential_0_3();
  float voltaje=adc0*(4.096f/32768.0f);
  float presion=((voltaje-VOLTAJE_MIN)/(VOLTAJE_MAX-VOLTAJE_MIN))*PRESION_MAX-ajusteCero;
  // Conserva escala, filtro y comportamiento fuera de rango del original.
  if(presion>0 && presion<PRESION_MAX+10)
    presFiltrada=calcularMediaMovil(filtrarEMA(presion,presFiltrada,ALPHA_PRES));
  else presFiltrada=0;
  if(cantidad<CAPACIDAD){
    bool resumen=(int32_t)(instante-proximoResumen)>=0;
    if(resumen)proximoResumen+=((instante-proximoResumen)/PERIODO_RESUMEN+1)*PERIODO_RESUMEN;
    cola[(cabeza+cantidad)%CAPACIDAD]={(uint64_t)tv.tv_sec*1000+tv.tv_usec/1000,++secuencia,instante,presFiltrada,presion,tempFiltrada,tempDS,pesoNano,resumen};
    cantidad++;
  }else perdidasCola++;
}

void atenderTemperaturas() {
  unsigned long ahora=millis();
  if((int32_t)(ahora-proximaTemperatura)>=0 && faseMAX==0){
    proximaTemperatura=ahora+PERIODO_TEMPERATURA;
    // Mismo single-shot de Adafruit, separado en fases para no detener presion.
    sensorMAX.clearFault(); sensorMAX.enableBias(true); inicioMAX=millis(); faseMAX=1;

  }
  if(faseMAX==1 && millis()-inicioMAX>=10){
    // Configuracion original: bias, single-shot, PT100 de 2 hilos, filtro 60 Hz.
    uint8_t comando[2]={0x80,0xA0}; maxSPI.write(comando,2);
    inicioMAX=millis();faseMAX=2;
  }else if(faseMAX==2 && millis()-inicioMAX>=65){
    uint8_t direccion=MAX31865_RTDMSB_REG, datos[2]={0,0};
    bool ok=maxSPI.write_then_read(&direccion,1,datos,2);
    uint16_t raw=((uint16_t)datos[0]<<8)|datos[1];
    uint8_t fallo=sensorMAX.readFault();sensorMAX.enableBias(false);
    float t=sensorMAX.calculateTemperature(raw>>1,100.0,RREF);
    if(!ok || fallo || (raw&1) || !isfinite(t) || t < -50 || t > 200){tempFiltrada=NAN;sensorMAX.clearFault();}
    else tempFiltrada=filtrarEMA(t,tempFiltrada,ALPHA_TEMP);
    if(tempFiltrada>umbralTemp && !activadoPermanente){digitalWrite(RL,HIGH);activadoPermanente=true;}
    faseMAX=0;
  }
  atenderTemperaturaExterna();
  if((int32_t)(millis()-proximoLCD)>=0 && (int32_t)(proximaPresion-millis())>20){
    proximoLCD=millis()+1000;
    char texto[32];lcd.setCursor(0,0);
    snprintf(texto,sizeof(texto),"T:%5.1f T:%5.1f  ",tempFiltrada,tempDS);lcd.print(texto);
    lcd.setCursor(0,1);snprintf(texto,sizeof(texto),"p:%6.1f Br     ",presFiltrada);lcd.print(texto);
  }
}

// Cada llamada realiza un paso breve; nunca espera con delay ni bucles de conversion.
void falloTemperaturaExterna(const char* motivo) {
  ++erroresDS;tempDS=NAN;faseDS=0;
  Serial.printf("DS18B20: %s; fallos=%lu\n",motivo,(unsigned long)erroresDS);
}

void atenderTemperaturaExterna() {
  unsigned long ahora=millis();
  if(mode!="TEMP"){faseDS=0;tempDS=NAN;return;}
  // Prioridad a la siguiente adquisicion de presion (100 ms).
  if((int32_t)(proximaPresion-ahora)<20)return;
  if(faseDS==0){
    if((int32_t)(ahora-proximaDS)<0)return;
    proximaDS=ahora+PERIODO_TEMP_EXTERNA;
    if(!direccionDSValida){
      direccionDSValida=sensors.getAddress(direccionDS,0) && direccionDS[0]==0x28;
      if(!direccionDSValida){falloTemperaturaExterna("direccion no detectada");return;}
    }
    if(!oneWire.reset()){falloTemperaturaExterna("sin pulso de presencia");return;}
    sensors.requestTemperatures();inicioDS=millis();revisionDS=inicioDS+DS_ESPERA_MIN;
    intentosDS=0;faseDS=1;return;
  }
  if((int32_t)(ahora-revisionDS)<0)return;
  if(faseDS==1){
    if(sensors.isConversionComplete()){faseDS=2;revisionDS=ahora;return;}
    if(ahora-inicioDS>=DS_TIMEOUT){falloTemperaturaExterna("conversion no termina");return;}
    revisionDS=ahora+20;return;
  }
  // Leer directamente por direccion guardada: no buscar el sensor cada vez.
  uint8_t scratch[9]={0};const char* error=nullptr;
  bool leido=sensors.readScratchPad(direccionDS,scratch);
  bool todoCero=true;for(uint8_t i=0;i<9;i++)if(scratch[i])todoCero=false;
  if(!leido)error="fallo al leer bus";
  else if(todoCero||OneWire::crc8(scratch,8)!=scratch[8])error="datos/CRC invalidos";
  else {
    int16_t raw=(int16_t)(((uint16_t)scratch[1]<<8)|scratch[0]);
    switch(scratch[4]&0x60){case 0x00:raw&=~7;break;case 0x20:raw&=~3;break;case 0x40:raw&=~1;break;}
    float t=raw/16.0f;
    if(t < -55 || t > 125)error="temperatura fuera de rango";
    else {tempDS=t;faseDS=0;return;}
  }
  ++intentosDS;
  Serial.printf("DS18B20: intento %u/%u, %s\n",intentosDS,DS_MAX_INTENTOS,error);
  if(intentosDS>=DS_MAX_INTENTOS){falloTemperaturaExterna(error);return;}
  revisionDS=millis()+20; // Releer la misma conversion sin bloquear la presion.
}

void abrirPeticion(uint8_t tipo,const char* ruta,const String& cuerpo="") {
  tipoRed=tipo;respuesta="";bytesEnviados=0;bytesConfirmadosTCP=0;salidaPendiente=false;redTerminada=false;
  peticion=String(tipo==1?"POST ":"GET ")+ruta+" HTTP/1.1\r\nHost: servidor.example\r\nConnection: close\r\n";
  if(tipo==1)peticion+="Content-Type: application/x-www-form-urlencoded\r\nContent-Length: "+String(cuerpo.length())+"\r\n";
  peticion+="\r\n";peticion+=cuerpo;inicioRed=millis();redActiva=true;
  if(!red.connect(IPAddress(192,168,0,129),80))redTerminada=true;
}

void prepararLote() {
  if(!enLote)enLote=min(cantidad,MAX_LOTE);
  String cuerpo=String("boot=")+arranque+"&token="+CREDENCIAL+"&data=";cuerpo.reserve(8192);
  for(uint16_t i=0;i<enLote;i++){
    const Muestra& m=cola[(cabeza+i)%CAPACIDAD];
    char tiempo[24];snprintf(tiempo,sizeof(tiempo),"%llu",(unsigned long long)m.tiempoMs);
    cuerpo+=String(m.secuencia)+","+tiempo+","+String(m.relojMs)+","+String(m.presionSinFiltro,4)+","+String(m.presion,2)+","+String(m.t1,1)+","+String(m.t2,1)+","+String(m.peso,2)+","+(m.resumen?"1":"0")+"%0A";
  }
  abrirPeticion(1,"/pressure_sync.php",cuerpo);
}

void finalizarPeticion() {
  bool ok=respuesta.startsWith("HTTP/1.1 200 ")||respuesta.startsWith("HTTP/1.0 200 ");
  int inicio=respuesta.indexOf("\r\n\r\n");String cuerpo=inicio>=0?respuesta.substring(inicio+4):"";
  if(tipoRed==1){
    unsigned long confirmado=0;char bootConfirmado[33]={0};
    int pos=cuerpo.indexOf("ACK ");
    if(ok && pos>=0 && sscanf(cuerpo.c_str()+pos,"ACK %32s %lu",bootConfirmado,&confirmado)==2 && strcmp(bootConfirmado,arranque)==0 && confirmado==cola[(cabeza+enLote-1)%CAPACIDAD].secuencia){
      Serial.printf("ACK: %u muestras; cola=%u edad=%lu ms red=%lu ms perdidas=%lu plazos=%lu\n",enLote,cantidad-enLote,(unsigned long)(millis()-cola[(cabeza+enLote-1)%CAPACIDAD].relojMs),(unsigned long)(millis()-inicioRed),(unsigned long)perdidasCola,(unsigned long)plazosPerdidos);
      cabeza=(cabeza+enLote)%CAPACIDAD;cantidad-=enLote;enLote=0;
      if(cantidad>=MAX_LOTE)proximoEnvio=millis()+20;
    }else {
      Serial.printf("Sin ACK: lote=%u TCP=%u/%u aceptados=%u red=%lu ms cola=%u perdidas=%lu\n",enLote,(unsigned)bytesConfirmadosTCP,(unsigned)peticion.length(),(unsigned)bytesEnviados,(unsigned long)(millis()-inicioRed),cantidad,(unsigned long)perdidasCola);
      Serial.println(respuesta.substring(0,respuesta.indexOf("\r\n")));
      Serial.println(cuerpo.substring(0,120));
    }
  }else if(ok && tipoRed==2){
    if(cuerpo.indexOf("TEMP")>=0)mode="TEMP";
    else if(cuerpo.indexOf("BUZZER")>=0)mode="BUZZER";
    siguienteControl=3;
  }else if(ok && tipoRed==3 && cuerpo.indexOf("AJUSTAR_CERO")>=0){
    establecerCero();siguienteControl=4;
  }
  redActiva=false;redTerminada=false;
}

void atenderRed() {
  if(redActiva){
    continuarEscritura();
    if(redTerminada || httpResponseComplete(respuesta.c_str(),respuesta.length())){red.close(true);finalizarPeticion();}
    else if(millis()-inicioRed>=10000){red.close(true);redTerminada=true;}
    return;
  }
  if(WiFi.status()!=WL_CONNECTED)return;
  if(siguienteControl){uint8_t tarea=siguienteControl;siguienteControl=0;abrirPeticion(tarea,tarea==3?"/cmd.txt":"/clear_cmd.php");return;}
  if((int32_t)(millis()-proximoControl)>=0){proximoControl=millis()+PERIODO_CONTROL;abrirPeticion(2,"/mode.txt");return;}
  if(cantidad && (int32_t)(millis()-proximoEnvio)>=0){proximoEnvio=millis()+PERIODO_ENVIO;prepararLote();}
}

void loop() {
  unsigned long ahora=millis();
  if((int32_t)(ahora-proximaPresion)>=0){
    unsigned long saltos=(ahora-proximaPresion)/PERIODO_PRESION;
    plazosPerdidos+=saltos;proximaPresion+=(saltos+1)*PERIODO_PRESION;medirPresion();
  }
  atenderTemperaturas();
  // Se conserva la entrada opcional del Nano; sin Nano la columna peso queda nan.
  static String entrada;
  for(uint8_t n=0;n<32 && Serial.available();n++){
    char c=Serial.read();
    if(c=='\n'||c=='\r'){entrada.trim();if(entrada.startsWith("P:"))pesoNano=entrada.substring(2).toFloat();entrada="";}
    else {entrada+=c;if(entrada.length()>20)entrada="";}
  }
  atenderRed();delay(0);
}

```

## servidor-version7.1/clear_data.php

```php
<?php
session_start();
if (!isset($_SESSION['usuario'])) {
    header("Location: login.php");
    exit;
}

$archivo = 'data/electronica.csv';

// OPCIÓN: vaciar el archivo y dejar solo el encabezado (si lo querés)
$fp = fopen($archivo, 'w');
if ($fp) {
    // Si tu CSV tiene encabezado, lo escribís acá.
    // Si NO usás encabezado, podés comentar esta línea.
    // fwrite($fp, "fecha,presion,temperatura\n");
    fclose($fp);
}

// Volver al panel principal (cambiá 'index.php' si tu archivo se llama distinto)
header("Location: main.php");
exit;

```

## servidor-version7.1/download_csv.php

```php
<?php
// download_csv.php
session_start();

// Verificar que el usuario está logueado
if (!isset($_SESSION['usuario'])) {
    header("Location: login.php");
    exit;
}

$archivo = 'data/electronica.csv';

// Verificar que el archivo existe
if (!file_exists($archivo)) {
    die('❌ El archivo no existe');
}

// Verificar que se puede leer
if (!is_readable($archivo)) {
    die('❌ No se puede leer el archivo');
}

// Forzar descarga
header('Content-Description: File Transfer');
header('Content-Type: text/csv; charset=UTF-8');
header('Content-Disposition: attachment; filename="electronica_' . date('Y-m-d_H-i-s') . '.csv"');
header('Content-Length: ' . filesize($archivo));
header('Cache-Control: no-cache, must-revalidate');
header('Pragma: no-cache');
header('Expires: 0');

// Leer y enviar el archivo
readfile($archivo);
exit;
?>
```

## servidor-version7.1/get_dashboard_data.php

```php
<?php
// get_dashboard_data.php
header('Content-Type: application/json');

function get_latest_data_json($file) {
    $default = [
        'fecha' => 'N/A',
        'presion' => 'N/A',
        'temperatura' => 'N/A',
        'temperaturaK' => 'N/A',
        'pesoNano' => 'N/A'
    ];
    
    if (!file_exists($file)) {
        return $default;
    }
    
    $lines = file($file);
    $lines = array_filter($lines, function($line) {
        return trim($line) !== '';
    });
    
    if (empty($lines)) {
        return $default;
    }
    
    // Tomar la última línea
    $last_line = trim(end($lines));
    $campos = explode(',', $last_line);
    $campos = array_map('trim', $campos);
    
    if (count($campos) >= 5) {
        return [
            'fecha' => $campos[0],
            'presion' => $campos[1],
            'temperatura' => $campos[2],
            'temperaturaK' => $campos[3],
            'pesoNano' => $campos[4]
        ];
    }
    
    return $default;
}

$latest_data = get_latest_data_json('data/electronica.csv');
echo json_encode($latest_data);
?>
```

## servidor-version7.1/get_latest_table.php

```php
<?php
// get_latest_table.php
header('Content-Type: text/html; charset=utf-8');

$archivo = 'data/electronica.csv';
$output = '';

if (!file_exists($archivo)) {
    echo "<tr><td colspan='5'>Sin datos</td></tr>";
    exit;
}

$lines = file($archivo);
$lines = array_filter($lines, function($line) {
    return trim($line) !== '';
});

if (empty($lines)) {
    echo "<tr><td colspan='5'>Sin datos</td></tr>";
    exit;
}

$rows = array_reverse($lines);
$count = 0;

foreach ($rows as $linea) {
    if ($count++ >= 20) break;
    
    $linea = trim($linea);
    if (empty($linea)) continue;
    
    $campos = explode(',', $linea);
    $campos = array_map('trim', $campos);
    
    if (count($campos) >= 5) {
        $output .= "<tr>";
        $output .= "<td>" . htmlspecialchars($campos[0]) . "</td>";
        $output .= "<td>" . htmlspecialchars($campos[1]) . "</td>";
        $output .= "<td>" . htmlspecialchars($campos[2]) . "</td>";
        $output .= "<td>" . htmlspecialchars($campos[3]) . "</td>";
        $output .= "<td>" . htmlspecialchars($campos[4]) . "</td>";
        $output .= "</tr>";
    }
}

echo $output;
?>
```

## servidor-version7.1/login.php

```php
<?php
session_start();

// Si ya hay sesión iniciada, ir directo al main
if (isset($_SESSION['usuario'])) {
    header("Location: main.php");
    exit;
}

// Procesar el formulario
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $usuario_valido = getenv("IOT_USER") ?: "";
    $clave_valida = getenv("IOT_PASSWORD") ?: "";

    $usuario = $_POST['username'] ?? '';
    $clave = $_POST['password'] ?? '';

    if ($usuario_valido !== '' && $clave_valida !== '' && $usuario === $usuario_valido && $clave === $clave_valida) {
        $_SESSION['usuario'] = $usuario;
        header("Location: main.php");
        exit;
    } else {
        $error = "Usuario o contraseña incorrectos.";
    }
}
?>
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Iniciar Sesión</title>
<style>
body {
    font-family: Arial, sans-serif;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    background-color: #f0f0f0;
}
form {
    background: white;
    padding: 20px;
    border-radius: 5px;
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
    width: 300px;
}
input[type="text"], input[type="password"] {
    width: 100%;
    padding: 10px;
    margin: 5px 0 10px;
    border: 1px solid #ccc;
    border-radius: 4px;
}
input[type="submit"] {
    background-color: #4CAF50;
    color: white;
    border: none;
    padding: 10px;
    cursor: pointer;
    border-radius: 4px;
    width: 100%;
}
.error {
    color: red;
    font-size: 14px;
    text-align: center;
}
</style>
</head>
<body>

<form method="post" action="">
    <h2>UIDET IEA</h2>
    <input type="text" name="username" placeholder="Usuario" required>
    <input type="password" name="password" placeholder="Contraseña" required>
    <input type="submit" value="Ingresar">
    <?php if (isset($error)): ?>
        <p class="error"><?php echo $error; ?></p>
    <?php endif; ?>
</form>

</body>
</html>

```

## servidor-version7.1/main.php

```php
<?php
session_start();
if (!isset($_SESSION['usuario'])) {
    header("Location: login.php");
    exit;
}

// Función para leer los últimos datos del CSV para el dashboard
function get_latest_data($file) {
    if (file_exists($file)) {
        $lines = file($file);
        if (!empty($lines)) {
            $last_line = trim(end($lines));
            $data = str_getcsv($last_line);
            if (count($data) >= 5) {
                return [
                    'fecha' => $data[0],
                    'presion' => $data[1], 
                    'temperatura' => $data[2], 
                    'temperaturaK' => $data[3],
                    'pesoNano' => $data[4]
                ];
            }
        }
    }
    return null;
}

// Leer modo actual si existe el archivo
$modo_actual = '';
if (file_exists('mode.txt')) {
    $modo_actual = trim(file_get_contents('mode.txt'));
}

$latest_data = get_latest_data('data/electronica.csv');
?>
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>UIDET IEA - Panel Principal</title>
    <style>
        body {
            font-family: 'Segoe UI', Arial, sans-serif;
            padding: 20px;
            background-color: #e9ecef;
            margin: 0;
        }
        .header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 25px;
            background-color: #fff;
            padding: 15px;
            border-radius: 8px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
        }
        .header h2 {
            margin: 0;
            color: #0056b3;
        }
        .header img {
            height: 50px;
        }
        .logout-link {
            text-align: right;
            margin-bottom: 15px;
        }
        .logout-link a {
            color: #dc3545;
            text-decoration: none;
            font-weight: bold;
        }
        .tabs-container {
            background-color: #fff;
            border-radius: 8px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
            margin-bottom: 20px;
        }
        .tabs {
            display: flex;
            border-bottom: 1px solid #dee2e6;
        }
        .tab {
            padding: 12px 20px;
            cursor: pointer;
            transition: background 0.3s, color 0.3s;
            color: #000;
            border-right: 1px solid #dee2e6;
        }
        .tab:last-child {
            border-right: none;
        }
        .tab:hover {
            background-color: #f8f9fa;
        }
        .tab.active {
            background-color: #007bff;
            color: white;
            font-weight: bold;
        }
        .content {
            display: none;
            padding: 20px;
        }
        .content h3 {
            color: #333;
            border-bottom: 1px solid #ccc;
            padding-bottom: 10px;
            margin-top: 0;
        }
        .dashboard-cards {
            display: flex;
            gap: 20px;
            margin-bottom: 30px;
            flex-wrap: wrap;
        }
        .card {
            background-color: #f8f9fa;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 1px 3px rgba(0,0,0,0.1);
            flex: 1 1 200px;
            text-align: center;
        }
        .card .value {
            font-size: 2em;
            font-weight: bold;
            color: #007bff;
        }
        .card .value.small-text {
            font-size: 1.2em;
        }
        .card .label {
            color: #6c757d;
            margin-top: 5px;
            font-size: 0.9em;
        }
        input, button {
            margin: 8px 0;
            padding: 10px;
            border-radius: 4px;
            border: 1px solid #ccc;
            width: 100%;
            box-sizing: border-box;
        }
        button {
            background-color: #28a745;
            color: white;
            border: none;
            cursor: pointer;
            font-weight: bold;
        }
        button:hover {
            background-color: #218838;
        }
        button.danger {
            background-color: #dc3545;
        }
        button.danger:hover {
            background-color: #c82333;
        }
        button.primary {
            background-color: #007bff;
        }
        button.primary:hover {
            background-color: #0069d9;
        }
        .forms-container {
            display: flex;
            gap: 20px;
            margin-bottom: 30px;
            flex-wrap: wrap;
        }
        .form-card {
            flex: 1 1 250px;
            padding: 20px;
            background-color: #f8f9fa;
            border-radius: 8px;
            box-shadow: 0 1px 3px rgba(0,0,0,0.1);
        }
        .form-card h4 {
            margin-top: 0;
            color: #333;
            border-bottom: 1px solid #dee2e6;
            padding-bottom: 10px;
        }
        .meter-container {
            width: 100%;
            background-color: #e0e0e0;
            border-radius: 5px;
            margin-top: 10px;
            overflow: hidden;
            height: 25px;
        }
        .meter-fill {
            height: 100%;
            background-color: #28a745;
            width: 0%;
            text-align: right;
            padding-right: 5px;
            line-height: 25px;
            color: white;
            font-size: 0.8em;
            font-weight: bold;
            transition: width 0.5s ease-in-out;
            white-space: nowrap;
        }
        .meter-fill.warning {
            background-color: #ffc107;
            color: #000;
        }
        .meter-fill.alert {
            background-color: #dc3545;
        }
        .data-table {
            border-collapse: collapse;
            width: 100%;
            margin-top: 20px;
            margin-bottom: 20px;
            border-radius: 5px;
            overflow: hidden;
            box-shadow: 0 1px 3px rgba(0,0,0,0.1);
        }
        .data-table th, .data-table td {
            border: 1px solid #dee2e6;
            padding: 12px;
            text-align: center;
        }
        .data-table th {
            background-color: #007bff;
            color: white;
        }
        .data-table tr:nth-child(even) {
            background-color: #f2f2f2;
        }
        .data-table tr:hover {
            background-color: #e9ecef;
        }
        .action-buttons {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }
        .radio-group {
            text-align: left;
            margin: 10px 0;
        }
        .radio-group input[type="radio"] {
            width: auto;
            margin-right: 5px;
        }
        .alert {
            padding: 15px;
            background-color: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
            border-radius: 4px;
            margin-bottom: 20px;
        }
    </style>
    <script>
    function showContent(id, element) {
        const contents = document.querySelectorAll('.content');
        contents.forEach(c => c.style.display = 'none');
        const tabs = document.querySelectorAll('.tab');
        tabs.forEach(t => t.classList.remove('active'));
        document.getElementById(id).style.display = 'block';
        if (element) {
            element.classList.add('active');
        }
    }

    function updateDashboardData() {
        fetch('get_dashboard_data.php?' + new Date().getTime())
            .then(response => {
                if (!response.ok) {
                    throw new Error('Error en la respuesta del servidor');
                }
                return response.json();
            })
            .then(data => {
                // Actualizar valores
                document.getElementById('presion-value').textContent = data.presion || 'N/A';
                document.getElementById('temperatura-value').textContent = data.temperatura || 'N/A';
                document.getElementById('temperaturaK-value').textContent = data.temperaturaK || 'N/A';
                document.getElementById('pesoNano-value').textContent = data.pesoNano || 'N/A';
                document.getElementById('fecha-value').textContent = data.fecha || 'N/A';

                // Actualizar barras
                updateMeters(data);
            })
            .catch(error => {
                console.error('Error al actualizar dashboard:', error);
            });

        fetch('get_latest_table.php?' + new Date().getTime())
            .then(response => response.text())
            .then(html => {
                const tableBody = document.getElementById('data-table-body');
                if (tableBody) {
                    tableBody.innerHTML = html;
                }
            })
            .catch(error => {
                console.error('Error al actualizar tabla:', error);
            });
    }

    function updateMeters(data) {
        // Temperatura interna
        const meterTemp = document.getElementById('temp-meter');
        if (meterTemp) {
            const tempValue = parseFloat(data.temperatura) || 0;
            const maxTemp = 100.0;
            let percT = Math.min(100, Math.max(0, (tempValue / maxTemp) * 100));
            
            meterTemp.style.width = percT + '%';
            meterTemp.textContent = tempValue.toFixed(1) + '°C';
            
            meterTemp.classList.remove('warning', 'alert');
            if (tempValue > 80) meterTemp.classList.add('warning');
            if (tempValue > 95) meterTemp.classList.add('alert');
        }

        // Temperatura externa
        const meterTempK = document.getElementById('tempK-meter');
        if (meterTempK) {
            const tempValueK = parseFloat(data.temperaturaK) || 0;
            const maxTempK = 100.0;
            let percTK = Math.min(100, Math.max(0, (tempValueK / maxTempK) * 100));
            
            meterTempK.style.width = percTK + '%';
            meterTempK.textContent = tempValueK.toFixed(1) + '°C';
            
            meterTempK.classList.remove('warning', 'alert');
            if (tempValueK > 80) meterTempK.classList.add('warning');
            if (tempValueK > 95) meterTempK.classList.add('alert');
        }

        // Peso
        const meterpesoNa = document.getElementById('pesoN-meter');
        if (meterpesoNa) {
            const pesoNValue = parseFloat(data.pesoNano) || 0;
            const maxpesoN = 500.0;
            let perKG = Math.min(100, Math.max(0, (pesoNValue / maxpesoN) * 100));
            
            meterpesoNa.style.width = perKG + '%';
            meterpesoNa.textContent = pesoNValue.toFixed(2) + ' KG';
            
            meterpesoNa.classList.remove('warning', 'alert');
            if (pesoNValue > 60) meterpesoNa.classList.add('warning');
            if (pesoNValue > 80) meterpesoNa.classList.add('alert');
        }

        // Presión
        const meterPress = document.getElementById('press-meter');
        if (meterPress) {
            const presValue = parseFloat(data.presion) || 0;
            const maxPress = 250.0;
            let percP = Math.min(100, Math.max(0, (presValue / maxPress) * 100));
            
            meterPress.style.width = percP + '%';
            meterPress.textContent = presValue.toFixed(2) + ' bar';
            
            meterPress.classList.remove('warning', 'alert');
            if (presValue > 200) meterPress.classList.add('warning');
            if (presValue > 230) meterPress.classList.add('alert');
        }
    }

    document.addEventListener('DOMContentLoaded', () => {
        // Mostrar primera pestaña
        const firstTab = document.querySelector('.tab');
        if (firstTab) {
            showContent('electronica', firstTab);
        }
        
        // Actualizar datos
        updateDashboardData();
        
        // Actualizar cada 2 segundos
        setInterval(updateDashboardData, 2000);
    });

    window.addEventListener('focus', updateDashboardData);
    </script>
</head>
<body>
    <div class="header">
        <h2>UIDET IEA</h2>
        <img src="img/logo_uidet.png" alt="Logo UIDET">
    </div>

    <div class="logout-link">
        <a href="logout.php">Cerrar sesión</a>
    </div>

    <div class="tabs-container">
        <div class="tabs">
            <div class="tab" onclick="showContent('electronica', this)">NOVUS IOT</div>
            <div class="tab" onclick="showContent('rtt', this)">RTT</div>
            <div class="tab" onclick="showContent('taller', this)">Taller</div>
        </div>

        <!-- Sección ELECTRÓNICA -->
        <div class="content" id="electronica">
            <h3>Sensor TGN</h3>

            <h4>Últimos datos registrados:</h4>
            <div class="dashboard-cards">
                <!-- PRESIÓN -->
                <div class="card">
                    <div class="value">
                        <span id="presion-value"><?= $latest_data ? htmlspecialchars($latest_data['presion']) : 'N/A' ?></span> bar
                    </div>
                    <div class="label">Presión Actual</div>
                    <div class="meter-container">
                        <div class="meter-fill" id="press-meter"></div>
                    </div>
                </div>

                <!-- TEMPERATURA INTERNA -->
                <div class="card">
                    <div class="value">
                        <span id="temperatura-value"><?= $latest_data ? htmlspecialchars($latest_data['temperatura']) : 'N/A' ?></span> °C
                    </div>
                    <div class="label">Temperatura interna</div>
                    <div class="meter-container">
                        <div class="meter-fill" id="temp-meter"></div>
                    </div>
                </div>

                <!-- TEMPERATURA EXTERNA -->
                <div class="card">
                    <div class="value">
                        <span id="temperaturaK-value"><?= $latest_data && isset($latest_data['temperaturaK']) ? htmlspecialchars($latest_data['temperaturaK']) : 'N/A' ?></span> °C
                    </div>
                    <div class="label">Temperatura externa</div>
                    <div class="meter-container">
                        <div class="meter-fill" id="tempK-meter"></div>
                    </div>
                </div>

                <!-- PESO -->
                <div class="card">
                    <div class="value">
                        <span id="pesoNano-value"><?= $latest_data && isset($latest_data['pesoNano']) ? htmlspecialchars($latest_data['pesoNano']) : 'N/A' ?></span> KG
                    </div>
                    <div class="label">Peso aplicado</div>
                    <div class="meter-container">
                        <div class="meter-fill" id="pesoN-meter"></div>
                    </div>
                </div>

                <!-- FECHA -->
                <div class="card">
                    <div class="value small-text" id="fecha-value">
                        <?= $latest_data ? htmlspecialchars($latest_data['fecha']) : 'N/A' ?>
                    </div>
                    <div class="label">Última Actualización</div>
                </div>
            </div>

            <!-- FORMULARIOS -->
            <div class="forms-container">
                <!-- Set CERO -->
                <div class="form-card">
                    <h4>Control del sistema</h4>
                    <form method="post" action="set_ZERO.php">
                        <button type="submit" class="primary">Set CERO</button>
                    </form>
                </div>

                <!-- Registro Manual -->
                <div class="form-card">
                    <h4>Registrar datos (Manual)</h4>
                    <form method="post" action="save_data.php">
                        <label>Presión (bar):</label>
                        <input type="number" step="0.01" name="presion" required>
                        <label>Temperatura (°C):</label>
                        <input type="number" step="0.1" name="temperatura" required>
                        <button type="submit">Guardar datos</button>
                    </form>
                </div>

                <!-- Modo de operación -->
                <div class="form-card">
                    <h4>Modo de operación</h4>
                    <form method="post" action="set_mode.php">
                        <div class="radio-group">
                            <input type="radio" name="modo" value="BUZZER" id="buzzer" <?= $modo_actual == 'BUZZER' ? 'checked' : '' ?>>
                            <label for="buzzer">RELE</label><br>
                            <input type="radio" name="modo" value="TEMP" id="temp" <?= $modo_actual == 'TEMP' ? 'checked' : '' ?>>
                            <label for="temp">Temperatura externa</label>
                        </div>
                        <button type="submit" class="primary">Actualizar modo</button>
                    </form>
                </div>
            </div>

            <!-- HISTORIAL Y TABLA -->
            <h4>Historial completo:</h4>
            
            <?php if (file_exists('data/electronica.csv')): ?>
            <div class="action-buttons">
                <form method="get" action="download_csv.php" style="display:inline">
                    <button type="submit">Descargar CSV</button>
                </form>
                <form method="post" action="clear_data.php" style="display:inline" 
                      onsubmit="return confirm('¿Seguro que querés borrar todos los datos del ensayo?');">
                    <button type="submit" class="danger">Borrar todos los datos</button>
                </form>
            </div>
            <?php endif; ?>

            <table class="data-table">
                <thead>
                    <tr>
                        <th>Fecha/Hora</th>
                        <th>Presión (bar)</th>
                        <th>Temperatura interna (°C)</th>
                        <th>Temperatura externa (°C)</th>
                        <th>Peso (KG)</th>
                    </tr>
                </thead>
                <tbody id="data-table-body"></tbody>
            </table>
        </div>

        <!-- Sección RTT -->
        <div class="content" id="rtt">
            <h3>RTT</h3>
            <div class="alert">
                <p>SOLICITAR ACCESO.</p>
            </div>
        </div>

        <!-- Sección TALLER -->
        <div class="content" id="taller">
            <h3>Taller</h3>
            <div class="alert">
                <p>SOLICITAR ACCESO.</p>
            </div>
        </div>
    </div>
</body>
</html>

```

## servidor-version7.1/save_data.php

```php
<?php
// save_data.php
date_default_timezone_set('America/Argentina/Buenos_Aires');

$archivo = 'data/electronica.csv';
//$log_file = 'data/debug.log';

// Función para logging
/*function write_log($msg) {
    global $log_file;
    $fecha = date('Y-m-d H:i:s');
    file_put_contents($log_file, "[$fecha] $msg\n", FILE_APPEND);
}*/

//write_log("=== NUEVA RECEPCIÓN ===");

// Recibir datos
$input = '';

if(isset($_POST['data'])) {
    $input = trim($_POST['data']);
  //  write_log("Datos por POST length: " . strlen($input));
} 
else {
    $input = file_get_contents('php://input');
   // write_log("Datos por input length: " . strlen($input));
}

if(empty($input)) {
   // write_log("ERROR: No hay datos");
    echo "ERROR: No data";
    exit;
}

// Dividir por líneas (la ESP8266 envía múltiples líneas con \n)
$lineas = explode("\n", $input);
$lineas_guardadas = 0;

//write_log("Líneas recibidas: " . count($lineas));

foreach($lineas as $linea) {
    $linea = trim($linea);
    if(empty($linea)) continue;
    
    // Separar campos
    $campos = explode(',', $linea);
    $campos = array_map('trim', $campos);
    
    // Verificar que tenemos 5 campos
    if(count($campos) != 5) {
      //  write_log("Línea inválida (campos " . count($campos) . "): " . $linea);
        continue;
    }
    
    // Procesar timestamp
    $timestamp = $campos[0];
    
    if(is_numeric($timestamp)) {
        // Si tiene más de 10 dígitos, son milisegundos
        if(strlen($timestamp) > 10) {
            $timestamp = round($timestamp / 1000);
        }
        $fecha = date("Y-m-d H:i:s", $timestamp);
    } else {
        $fecha = $timestamp;
       // write_log("Timestamp no numérico: " . $timestamp);
    }
    
    // Formatear valores
    $presion = number_format((float)$campos[1], 2, '.', '');
    $temp_int = number_format((float)$campos[2], 1, '.', '');
    $temp_ext = number_format((float)$campos[3], 1, '.', '');
    $peso = number_format((float)$campos[4], 2, '.', '');
    
    // Crear línea para CSV
    $linea_csv = "$fecha,$presion,$temp_int,$temp_ext,$peso\n";
    
    // Guardar
    if(file_put_contents($archivo, $linea_csv, FILE_APPEND | LOCK_EX)) {
        $lineas_guardadas++;
    } else {
       // write_log("ERROR escribiendo: " . $linea_csv);
    }
}

//write_log("Líneas guardadas: $lineas_guardadas");
echo "OK: $lineas_guardadas líneas guardadas";
?>

```

## servidor-version7.1/set_mode.php

```php
<?php
 if (!isset($_POST["modo"])) {
   die("No mode set");
 }

 $modo = $_POST["modo"];

 if ($modo !=="BUZZER" && $modo !== "TEMP"){
  die("invalid mode");
 }

 file_put_contents("mode.txt",$modo . "\n" );
 
 header("Location: main.php#electronica");
exit; 

```

## servidor-version7.1/set_relay_temp.php

```php
<?php
// set_relay_temp.php

if ($_SERVER['REQUEST_METHOD'] === 'POST' && isset($_POST['setpoint_temp'])) {
    
    $setpoint = filter_input(INPUT_POST, 'setpoint_temp', FILTER_SANITIZE_NUMBER_FLOAT, FILTER_FLAG_ALLOW_FRACTION);
    $setpoint_file = 'data/setpoint.txt';

    if ($setpoint !== false) {
        // Guardamos solo el valor numérico en el archivo
        if (file_put_contents($setpoint_file, $setpoint) !== false) {
            // Si viene del navegador, redirigimos de vuelta a index.php
            if (strpos($_SERVER['HTTP_REFERER'] ?? '', 'index.php') !== false) {
                 header("Location: index.php");
                 exit;
            }
            echo "Set point guardado: " . $setpoint;
        } else {
            http_response_code(500);
            echo "ERROR: no se pudo escribir el archivo setpoint.txt";
        }
    } else {
        http_response_code(400);
        echo "ERROR: valor de temperatura inválido";
    }

} else {
    http_response_code(405);
    echo "ERROR: método no permitido";
}
?>

```

## servidor-version7.1/set_ZERO.php

```php
<?php

file_put_contents(__DIR__ . "/cmd.txt", "AJUSTAR_CERO\n");

header("Location:main.php#electronica");
exit;

```

