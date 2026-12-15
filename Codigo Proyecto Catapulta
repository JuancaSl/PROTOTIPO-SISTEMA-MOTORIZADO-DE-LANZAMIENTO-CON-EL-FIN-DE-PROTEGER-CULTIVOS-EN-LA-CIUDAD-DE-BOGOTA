#Codigo usado y cargado en la esp32 para su funcionamiento

#include <WiFi.h>
#include <WebServer.h>
#include <ESP32Servo.h>

// ======================================
// WIFI
// ======================================

const char* ssid = "Control_Servo";
const char* password = "12345678";

WebServer server(80);

// ======================================
// SERVOMOTORES
// ======================================

Servo servoPequeno;
Servo servoGrande;
Servo servoTercero;

const int pinPequeno = 14;
const int pinGrande = 13;
const int pinTercero = 12;

// ======================================
// SERVO PEQUENO
// ======================================

int posicionPequeno = 0;

// ======================================
// SERVO GRANDE
// ======================================

int posicionInicial = 0;
int posicionFinal = 90;
int posicionGrande = 0;

int velocidadGrande = 22;
int pausaGrande = 2000;

unsigned long tiempoGrande = 0;

int estadoGrande = 0;

bool programaActivo = false;

// ======================================
// CONTADOR DE LANZAMIENTOS
// ======================================

unsigned long numeroLanzamientos = 0;

// ======================================
// SERVO TERCERO - 360 GRADOS
// ======================================

const int servoDetenido = 90;
const int giroHorario = 0;
const int giroAntihorario = 180;

// Tiempo estimado de una vuelta completa
const unsigned long TIEMPO_VUELTA_MS = 1500;

float posicionActual360 = 0;

int posicionObjetivo360 = 0;

bool moviendoTercero = false;

int direccionTercero = 0;

unsigned long inicioMovimiento360 = 0;
unsigned long duracionMovimiento360 = 0;

float posicionInicio360 = 0;


// ======================================
// ACTUALIZAR POSICION DEL SERVO 360
// ======================================

void actualizarMovimientoTercero() {

    if (!moviendoTercero) {
        return;
    }

    unsigned long tiempoActual = millis();

    unsigned long transcurrido =
        tiempoActual - inicioMovimiento360;

    if (transcurrido >= duracionMovimiento360) {

        posicionActual360 = posicionObjetivo360;

        servoTercero.write(servoDetenido);

        moviendoTercero = false;

        Serial.println("Servo tercero detenido");

        return;
    }

    float gradosRecorridos =
        (float)transcurrido * 360.0 /
        TIEMPO_VUELTA_MS;

    posicionActual360 =
        posicionInicio360 +
        (direccionTercero * gradosRecorridos);

    while (posicionActual360 < 0) {
        posicionActual360 += 360;
    }

    while (posicionActual360 >= 360) {
        posicionActual360 -= 360;
    }

}


// ======================================
// MOVER SERVO TERCERO
// ======================================

void moverTercero(int objetivo) {

    if (programaActivo) {
        return;
    }

    actualizarMovimientoTercero();

    objetivo = constrain(objetivo, 0, 360);

    if (objetivo == 360) {
        objetivo = 0;
    }

    posicionObjetivo360 = objetivo;

    float diferencia =
        posicionObjetivo360 - posicionActual360;

    // Recorrido mas corto

    if (diferencia > 180) {
        diferencia -= 360;
    }

    if (diferencia < -180) {
        diferencia += 360;
    }

    if (abs(diferencia) < 1) {

        servoTercero.write(servoDetenido);

        moviendoTercero = false;

        return;
    }

    direccionTercero = (diferencia > 0) ? 1 : -1;

    posicionInicio360 = posicionActual360;

    duracionMovimiento360 =
        (unsigned long)(
            abs(diferencia) *
            TIEMPO_VUELTA_MS / 360.0
        );

    inicioMovimiento360 = millis();

    moviendoTercero = true;

    if (direccionTercero > 0) {
        servoTercero.write(giroAntihorario);
    }
    else {
        servoTercero.write(giroHorario);
    }

}


// ======================================
// PAGINA WEB
// ======================================

const char pagina[] PROGMEM = R"rawliteral(

<!DOCTYPE html>
<html lang="es">

<head>

<meta charset="UTF-8">

<meta name="viewport"
content="width=device-width, initial-scale=1.0">

<title>Control de Servos</title>

<style>

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 20px;
    background: #101827;
    color: white;
    font-family: Arial, sans-serif;
}

.contenedor {
    max-width: 450px;
    margin: auto;
}

h1 {
    text-align: center;
    margin-bottom: 5px;
}

.subtitulo {
    text-align: center;
    color: #94a3b8;
    margin-bottom: 25px;
}

.tarjeta {
    background: #1e293b;
    padding: 20px;
    border-radius: 16px;
    margin-bottom: 18px;
    border: 1px solid #334155;
}

h2 {
    font-size: 18px;
    margin-top: 0;
}

.descripcion {
    color: #94a3b8;
    font-size: 13px;
    margin-bottom: 18px;
}

.botones {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
}

button {
    border: none;
    border-radius: 10px;
    padding: 16px 10px;
    font-size: 16px;
    font-weight: bold;
    cursor: pointer;
    color: white;
}

.botonDistancia {
    background: #2563eb;
}

.botonDistancia.seleccionado {
    background: #0ea5e9;
    outline: 2px solid white;
}

.botonIniciar {
    background: #16a34a;
    width: 100%;
    margin-top: 12px;
}

.botonDetener {
    background: #dc2626;
    width: 100%;
    margin-top: 10px;
}

.estado {
    text-align: center;
    background: #0f172a;
    padding: 14px;
    border-radius: 10px;
    margin-top: 15px;
    color: #38bdf8;
    font-weight: bold;
}

/* CONTADOR */

.contador {
    text-align: center;
    background: #0f172a;
    border-radius: 12px;
    padding: 18px;
    margin-top: 18px;
}

.contadorTitulo {
    color: #94a3b8;
    font-size: 14px;
    margin-bottom: 8px;
}

.contadorNumero {
    font-size: 42px;
    font-weight: bold;
    color: #22c55e;
}

.valor {
    text-align: center;
    font-size: 32px;
    font-weight: bold;
    color: #38bdf8;
    margin: 15px;
}

input[type=range] {
    width: 100%;
    margin: 20px 0;
    accent-color: #38bdf8;
    cursor: pointer;
}

input:disabled {
    opacity: 0.35;
    cursor: not-allowed;
}

.referencias {
    display: flex;
    justify-content: space-between;
    color: #94a3b8;
    font-size: 12px;
}

.direccion {
    text-align: center;
    margin-top: 15px;
    color: #cbd5e1;
}

.bloqueado {
    color: #f87171;
}

.pie {
    text-align: center;
    color: #64748b;
    font-size: 12px;
    margin-top: 25px;
}

button:active {
    transform: scale(0.97);
}

button:disabled {
    opacity: 0.4;
    cursor: not-allowed;
}

</style>

</head>

<body>

<div class="contenedor">

<h1>CONTROL DE SERVOMOTORES</h1>

<p class="subtitulo">Sistema de control ESP32</p>


<!-- CONTROL DE DISTANCIA -->

<div class="tarjeta">

<h2>Control de distancia</h2>

<p class="descripcion">
Selecciona la distancia que deseas alcanzar.
</p>

<div class="botones">

<button class="botonDistancia seleccionado"
onclick="seleccionar(70,this)">
2.00 m
</button>

<button class="botonDistancia"
onclick="seleccionar(80,this)">
2.30 m
</button>

<button class="botonDistancia"
onclick="seleccionar(90,this)">
2.50 m
</button>

<button class="botonDistancia"
onclick="seleccionar(100,this)">
3.10 m
</button>

</div>

<button class="botonIniciar" id="btnIniciar"
onclick="iniciar()">
INICIAR
</button>

<button class="botonDetener" id="btnDetener"
onclick="detener()">
DETENER
</button>

<div class="estado" id="estado">
Sistema detenido
</div>


<!-- CONTADOR DE LANZAMIENTOS -->

<div class="contador">

<div class="contadorTitulo">
NUMERO DE LANZAMIENTOS
</div>

<div class="contadorNumero" id="contador">
0
</div>

</div>

</div>


<!-- CONTROL SERVO 360 -->

<div class="tarjeta">

<h2>Control de posición 360°</h2>

<p class="descripcion">
Selecciona la posición a la que deseas mover el servo.
</p>

<div class="valor">
<span id="valor">0</span>°
</div>

<input
type="range"
min="0"
max="360"
value="0"
step="1"
id="posicion"
oninput="mostrarValor()"
onchange="moverServo()"
>

<div class="referencias">

<span>0°</span>
<span>90°</span>
<span>180°</span>
<span>270°</span>
<span>360°</span>

</div>

<div class="direccion" id="estadoServo">
Servo en posición inicial
</div>

</div>

<p class="pie">
Control inalámbrico mediante ESP32
</p>

</div>


<script>

// ======================================
// SELECCIONAR DISTANCIA
// ======================================

function seleccionar(angulo, boton) {

    fetch("/seleccionar?angulo=" + angulo);

    document.querySelectorAll(".botonDistancia")
    .forEach(b => b.classList.remove("seleccionado"));

    boton.classList.add("seleccionado");

}


// ======================================
// INICIAR
// ======================================

function iniciar() {

    fetch("/iniciar");

    document.getElementById("estado").innerText =
    "Ciclo automático activo";

    document.getElementById("posicion").disabled = true;

    document.getElementById("estadoServo").innerText =
    "Control bloqueado durante el ciclo";

    document.getElementById("estadoServo").classList.add("bloqueado");

}


// ======================================
// DETENER
// ======================================

function detener() {

    fetch("/detener");

    document.getElementById("estado").innerText =
    "Sistema detenido - Servos regresando a 0°";

    document.getElementById("posicion").disabled = false;

    document.getElementById("estadoServo").innerText =
    "Control de posición habilitado";

    document.getElementById("estadoServo").classList.remove("bloqueado");

}


// ======================================
// MOSTRAR VALOR DE BARRA
// ======================================

function mostrarValor() {

    let valor = document.getElementById("posicion").value;

    document.getElementById("valor").innerText = valor;

}


// ======================================
// MOVER SERVO 360
// ======================================

function moverServo() {

    let valor = document.getElementById("posicion").value;

    fetch("/posicion360?valor=" + valor)
    .then(res => res.text())
    .then(data => {

        document.getElementById("estadoServo").innerText =
        data;

    });

}


// ======================================
// ACTUALIZAR CONTADOR
// ======================================

function actualizarContador() {

    fetch("/contador")
    .then(res => res.text())
    .then(numero => {

        document.getElementById("contador").innerText = numero;

    })
    .catch(error => {

        console.log("Error actualizando contador");

    });

}

// Consultar contador cada medio segundo

setInterval(actualizarContador, 500);

actualizarContador();

</script>

</body>
</html>

)rawliteral";


// ======================================
// CONFIGURAR SERVIDOR
// ======================================

void configurarServidor() {

    server.on("/", HTTP_GET, []() {

        server.send_P(200, "text/html", pagina);

    });


    // SELECCIONAR DISTANCIA

    server.on("/seleccionar", HTTP_GET, []() {

        if (server.hasArg("angulo") && !programaActivo) {

            int angulo = server.arg("angulo").toInt();

            if (angulo == 70 ||
                angulo == 80 ||
                angulo == 90 ||
                angulo == 100) {

                posicionFinal = angulo;

            }

        }

        server.send(200, "text/plain", "Distancia seleccionada");

    });


    // INICIAR CICLO

    server.on("/iniciar", HTTP_GET, []() {

        actualizarMovimientoTercero();

        servoTercero.write(servoDetenido);

        moviendoTercero = false;

        programaActivo = true;

        posicionGrande = 0;
        posicionPequeno = 0;

        servoGrande.write(0);
        servoPequeno.write(0);

        estadoGrande = 0;

        tiempoGrande = millis();

        server.send(200, "text/plain", "Ciclo iniciado");

    });


    // DETENER Y REGRESAR SERVOS A CERO

    server.on("/detener", HTTP_GET, []() {

        programaActivo = false;

        // Regresar servo grande a cero

        posicionGrande = 0;
        servoGrande.write(0);

        // Regresar servo pequeño a cero

        posicionPequeno = 0;
        servoPequeno.write(0);

        // Reiniciar estado del ciclo

        estadoGrande = 0;

        tiempoGrande = millis();

        server.send(200, "text/plain",
        "Sistema detenido. Servos regresando a cero");

    });


    // CONTROL POSICION SERVO 360

    server.on("/posicion360", HTTP_GET, []() {

        if (programaActivo) {

            server.send(403, "text/plain",
            "Detén el ciclo automático primero");

            return;

        }

        if (server.hasArg("valor")) {

            int objetivo = server.arg("valor").toInt();

            if (objetivo >= 0 && objetivo <= 360) {

                moverTercero(objetivo);

                server.send(200, "text/plain",
                "Moviendo hacia " + String(objetivo) + " grados");

                return;

            }

        }

        server.send(400, "text/plain", "Valor incorrecto");

    });


    // ENVIAR NUMERO DE LANZAMIENTOS

    server.on("/contador", HTTP_GET, []() {

        server.send(200, "text/plain",
        String(numeroLanzamientos));

    });


    server.begin();

}


// ======================================
// SETUP
// ======================================

void setup() {

    Serial.begin(115200);

    servoPequeno.attach(pinPequeno, 500, 2500);
    servoGrande.attach(pinGrande, 500, 2500);

    servoTercero.attach(pinTercero, 1000, 2000);

    servoPequeno.write(0);
    servoGrande.write(0);

    servoTercero.write(servoDetenido);

    WiFi.softAP(ssid, password);

    Serial.println();
    Serial.println("Servidor iniciado");

    Serial.print("Red WiFi: ");
    Serial.println(ssid);

    Serial.print("Direccion IP: ");
    Serial.println(WiFi.softAPIP());

    configurarServidor();

}


// ======================================
// LOOP PRINCIPAL
// ======================================

void loop() {

    server.handleClient();

    actualizarMovimientoTercero();

    if (!programaActivo) {
        return;
    }

    unsigned long tiempoActual = millis();


    // ESTADO 0: SUBIR

    if (estadoGrande == 0) {

        if (tiempoActual - tiempoGrande >= velocidadGrande) {

            tiempoGrande = tiempoActual;

            posicionGrande++;

            servoGrande.write(posicionGrande);

            if (posicionGrande >= posicionFinal) {

                estadoGrande = 1;

                tiempoGrande = tiempoActual;

                posicionPequeno = 90;

                servoPequeno.write(posicionPequeno);

            }

        }

    }


    // ESTADO 1: ESPERAR ARRIBA

    else if (estadoGrande == 1) {

        if (tiempoActual - tiempoGrande >= pausaGrande) {

            estadoGrande = 2;

            tiempoGrande = tiempoActual;

        }

    }


    // ESTADO 2: BAJAR

    else if (estadoGrande == 2) {

        if (tiempoActual - tiempoGrande >= velocidadGrande) {

            tiempoGrande = tiempoActual;

            posicionGrande--;

            servoGrande.write(posicionGrande);

            if (posicionGrande <= posicionInicial) {

                posicionGrande = 0;

                estadoGrande = 3;

                tiempoGrande = tiempoActual;

                posicionPequeno = 0;

                servoPequeno.write(posicionPequeno);

            }

        }

    }


    // ESTADO 3: ESPERAR ABAJO Y CONTAR CICLO

    else if (estadoGrande == 3) {

        if (tiempoActual - tiempoGrande >= pausaGrande) {

            // AUMENTAR NUMERO DE LANZAMIENTOS

            numeroLanzamientos++;

            Serial.print("Numero de lanzamientos: ");
            Serial.println(numeroLanzamientos);

            estadoGrande = 0;

            tiempoGrande = tiempoActual;

        }

    }

}
