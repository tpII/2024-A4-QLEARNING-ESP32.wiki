# Semana del 19/08
* Se selecciona el proyecto A4 - Crawler Robot con ESP32 a cargo del docente Alan Castelli.

***
# Semana del 24/08
* Comenzamos a investigar el algoritmo Q-Learning. Comenzamos a preparar el entorno de desarrollo de proteus y armamos un diagrama de bloques para identificar la conexión del robot crawler.
***
# Semana del 2/09
* Se entrega el Plan de Proyecto junto con su documentación correspondiente., se definen como objetivos:

1. Reestructurar y ensamblar el Robot Crawler adaptándolo de una Raspberry Pi a un ESP32.
2. El robot debe tomar la mejor decisión al moverse utilizando el algoritmo Q-Learning.
3. Se deben realizar tests unitarios para garantizar la cobertura del código en el ESP32.
* Se determina la distribución de trabajos entre el equipo y la puesta en marcha del desarrollo del servidor, código de Q-learning y conexionado

***
# Semana del 16/09
* Se realiza la entrega de los materiales de parte de la cátedra para la realización del proyecto.
* Se reconocen los componentes del hardware entregado y se realiza un análisis para determinar eventuales modificaciones en el proyecto


***
# Semana del 23/09
* Se determinan las tecnologías a utilizar para el desarrollo del servidor
* Se realizaron pruebas de funcionamiento sobre el hardware entregado del proyecto original, se llegó a la conclusión de que el código no se encontraba funcionando, o no se realizaron las pruebas correctamente
* Se siguió adelante en el análisis de la implementación del algoritmo de Q-Learning para el ESP

***
# Semana del 30/09
* Se desarrolló la lógica del servidor web utilizando Python y Django. Se creó el modelo para representar los datos recibidos por el microcontrolador y se creó el método POST para procesar los datos recibidos por el cliente y almacenarlos en una base de datos SQL. 
* Se determinó que se necesitarán dos divisores resistivos para la comunicación entre los encoders y el ESP32, puesto que estos envían señales de 5v y el ESP32 funciona a 3v3.
* Se realizó el esquemático preliminar del hardware
* Se comenzó a redactar el informe de avance.
***
# Semana del 07/10

***
# Semana del 14/10
* Se probó el hardware para verificar su funcionamiento. Se probaron los servos, enconders y ESP32 cada uno separado. 
* Fueron probados usando PlatformIO en VSCode pero después de charlar con Alan vimos que estaban probados con código de Arduino

***
# Semana del 21/10
* Los servos SG90 fueron probados usando el framework correspondiente: ESP-IDF. Se probó en primer lugar usando la información de la hoja de datos de los servos que indicaba que con un pulso de 1.5ms el servo se posicionaba en el centro (angulo 90°), con un pulso de 1ms alcanzaba su posición máxima izquierda (angulo 0°) y con un pulso de 2m alcanzaba su posición máxima derecha (angulo 180°). Con estos pulsos se pudo observar que el servo giraba entre 0° y 90°, por lo que fueron descartados dichos valores de pulso. Después de distintas configuraciones se encontró que:
El pulso adecuado para los 0° es de 0.5ms
El pulso adecuado para los 180° es de 2.3 ms

El código ejecutado es:
```c
#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "driver/ledc.h"
#include "esp_log.h"

// Definiciones para el control del servo
#define SERVO_MIN_PULSEWIDTH 500        // Pulso para 0 grados
#define SERVO_MAX_PULSEWIDTH 2300       // Pulso para 180 grados
#define SERVO_STEP 100                  // Step para ir sumando de a 100 pulsos
#define DELAY_MS 1000                   // Delay para la posición del servo

// Declaraciones de funciones (prototipos)
void servo_init(void);
void set_servo_position(uint32_t pulse_width, int angle);
uint32_t angle_to_pulse(int angle);

// Función para calcular el ancho de pulso basado en el ángulo
uint32_t angle_to_pulse(int angle) {
    return SERVO_MIN_PULSEWIDTH + ((SERVO_MAX_PULSEWIDTH - SERVO_MIN_PULSEWIDTH) * angle / 180);
}

// Configuración del canal LEDC (PWM) para controlar el servo
void servo_init(void) {
    // Configuración del temporizador LEDC
    ledc_timer_config_t ledc_timer = {
        .duty_resolution = LEDC_TIMER_16_BIT,
        .freq_hz = 50,
        .speed_mode = LEDC_LOW_SPEED_MODE,
        .timer_num = LEDC_TIMER_0
    };
    ledc_timer_config(&ledc_timer);

    // Configuración del canal LEDC
    ledc_channel_config_t ledc_channel = {
        .channel = LEDC_CHANNEL_0,
        .duty = 0,
        .gpio_num = 18,
        .speed_mode = LEDC_LOW_SPEED_MODE,
        .hpoint = 0,
        .timer_sel = LEDC_TIMER_0
    };
    ledc_channel_config(&ledc_channel);
}

// Función que posiciona el servo en el angulo dado
void set_servo_position(uint32_t pulse_width, int angle) {
    uint32_t duty_cycle = (pulse_width * 65535) / 20000;
    ledc_set_duty(LEDC_LOW_SPEED_MODE, LEDC_CHANNEL_0, duty_cycle);
    ledc_update_duty(LEDC_LOW_SPEED_MODE, LEDC_CHANNEL_0);
    printf("Servo en %d grados\n", angle);
}

void app_main(void) {
    servo_init();
    
    while (1) {
        // Barrido de 0° a 180°
        printf("Barrido de 0° a 180°\n");
        for (int angle = 0; angle <= 180; angle += 10) {
            uint32_t pulse = angle_to_pulse(angle);
            set_servo_position(pulse, angle);
            vTaskDelay(pdMS_TO_TICKS(DELAY_MS));
        }
        
        vTaskDelay(pdMS_TO_TICKS(2000)); //Espera 2 segundos
        
        // Barrido de 180° a 0°
        printf("Barrido de 180° a 0°\n");
        for (int angle = 180; angle >= 0; angle -= 10) {
            uint32_t pulse = angle_to_pulse(angle);
            set_servo_position(pulse, angle);
            vTaskDelay(pdMS_TO_TICKS(DELAY_MS));
        }
        
        vTaskDelay(pdMS_TO_TICKS(2000));
    }
}
```

* Se hizo el código para lograr que el **ESP32** se comporte como **AP**, utilizando el framework **ESP-IDF**. Para ello, se realizó la siguiente función "**wifi_init_softap**" para lograr generar una red Wifi con SSID y Contraseña definidas como constantes en el código del microcontrolador.
En el código, se utiliza el tipo de variable "**wifi_config_t**" para definir la configuración de la red y las funciones "**esp_wifi_set_mode**" para establecer el modo AP así como también la función "**esp_wifi_set_config**" para establecer la configuración utilizando la variable de tipo "**wifi_config_t**" y la posterior inicilización de la red con la función "**esp_wifi_start**"

El código ejecutado es:
```c
void wifi_init_softap() {
    esp_netif_init();
    esp_event_loop_create_default();
    esp_netif_create_default_wifi_ap();

    wifi_init_config_t cfg = WIFI_INIT_CONFIG_DEFAULT();
    esp_wifi_init(&cfg);

    wifi_config_t wifi_config = {
        .ap = {
            .ssid = AP_SSID,
            .ssid_len = strlen(AP_SSID),
            .password = AP_PASSWORD,
            .max_connection = MAX_STA_CONN,
            .authmode = WIFI_AUTH_WPA_WPA2_PSK,
        },
    };

    if (strlen(AP_PASSWORD) == 0) {
        wifi_config.ap.authmode = WIFI_AUTH_OPEN;
    }

    esp_wifi_set_mode(WIFI_MODE_AP);
    esp_wifi_set_config(ESP_IF_WIFI_AP, &wifi_config);
    esp_wifi_start();

    printf("Punto de acceso inicializado: SSID:%s\n", AP_SSID);
}

```
* Se realizó una función para realizar una **solicitud HTTP** de tipo **POST** al servidor destino que utilizaremos, utilizando el framework **ESP-IDF**.
Para iniciar la sesión HTTP entre el cliente (ESP32) y el servidor (Notebook), se utiliza la función "**esp_http_client_init**". Tras ello, se establece el tipo de método HTTP (POST) y los datos a ser enviados. Para realizar la transferencia del dato por medio de HTTP, se utiliza la función "**esp_http_client_perform**". Luego, cierra la sesión HTTP utilizando la función "**esp_http_client_cleanup**".

```c
#include "esp_http_client.h"
void http_post(const char *url, const char *post_data) {
    esp_http_client_config_t config = {
        .url = url,
        .event_handler = http_event_handler,
    };
    esp_http_client_handle_t client = esp_http_client_init(&config);

    esp_http_client_set_method(client, HTTP_METHOD_POST);
    esp_http_client_set_post_field(client, post_data, strlen(post_data));

    esp_err_t err = esp_http_client_perform(client);
    if (err == ESP_OK) {
        printf("POST enviado con éxito, código de respuesta: %d\n", 
               esp_http_client_get_status_code(client));
    } else {
        printf("Error en el POST: %s\n", esp_err_to_name(err));
    }

    esp_http_client_cleanup(client);
}
```


* Se probaron los encoders utilizando el framework ESP-IDF. Para ello, se hizo un código que pueda ser capaz de interpretar la detección de un objeto por parte del infrarrojo del sensor como una interrupción en el microcontrolador, con el objetivo de incrementar una variable contador y poder analizar su correcto funcionamiento. 
Se definió una estructura llamada "**encoder_t**" para almacenar el pin asociado al encoder en el microcontrolador y la variable contador del mismo.
Se desarrolló una función llamada "**encoder_init**" que recibe la variable de tipo "**encoder_t**" y el pin al cual se le asociará al microcontrolador.
Se definieron las funciones "**encoder_get_count**" y "**encoder_reset_count**" para obtener y reiniciar el contador asociado al encoder que se recibe como parámetro.
Se definió el comportamiento de la interrupción asociada al encoder "**encoder_isr_handler**" que se encarga de incrementar la variable contador asociada al mismo.

Código "**encoder.h**":
```c
#ifndef ENCODER_H
#define ENCODER_H

#include <stdint.h>

typedef struct {
    int pin_out;
    volatile int32_t count;
} encoder_t;

// Prototipos de funciones
void encoder_init(encoder_t *encoder, int pin_out);
int32_t encoder_get_count(encoder_t *encoder);
void encoder_reset_count(encoder_t *encoder);
void encoder_isr_handler(void *arg);

#endif // ENCODER_H
```

Código "**encoder.c**"
```c
#include "encoder.h"
#include "driver/gpio.h"

void IRAM_ATTR encoder_isr_handler(void *arg) {
    encoder_t *encoder = (encoder_t *)arg;
    encoder->count++;
}

void encoder_init(encoder_t *encoder, int pin_out) {
    encoder->pin_out = pin_out;
    encoder->count = 0;
    gpio_config_t io_conf = {
        .intr_type = GPIO_INTR_POSEDGE,  //Flanco de subida
        .mode = GPIO_MODE_INPUT,
        .pin_bit_mask = (1ULL << pin_out),
        .pull_up_en = GPIO_PULLUP_ENABLE,
    };
    gpio_config(&io_conf);
    gpio_install_isr_service(0);
    gpio_isr_handler_add(pin_out, encoder_isr_handler, (void *)encoder);
}

int32_t encoder_get_count(encoder_t *encoder) {
    return encoder->count;
}

void encoder_reset_count(encoder_t *encoder) {
    encoder->count = 0;
}
```

***
# Semana del 28/10
* Se está trabajando en el código que controla la posición de los servos para lo que seria el hombro y el codo de brazo del robot. Como problema aquí se presentó la pregunta de cuanto es el ángulo de movimiento de cada servo y de que valores de ángulos son lo correctos para los limites de movimiento. 
Hasta el 31/10 no se a podido probar el código desarrollado a raíz de que se quebró la pieza de agarre al chasis del robot. Esta pieza ya fue respuesta

* Por otra parte, se realizó la lógica de implementación del algoritmo Q, realizando una simulación que permite visualizar la ejecución del algoritmo en el ESP, pero sin tener en cuenta parametros de hardware reales (encoder y servos)
Se incluyen las bibliotecas necesarias para la funcionalidad del ESP32 y se definen constantes que representan el número de estados y acciones, así como los límites de movimiento de los servos.
```c
#include <stdio.h> 
#include <stdlib.h> 
#include <string.h> 
#include "freertos/FreeRTOS.h" 
#include "freertos/task.h" 
#include "esp_system.h"

#define ROW_NUM 4 
#define ACT_NUM 4 
#define MAX_POSITION 90 // maxima posición (grados) 
#define MIN_POSITION 0 
```
* Se define una estructura que contiene la tabla Q (matriz de valores de acción para cada estado) y parámetros del algoritmo como epsilon, alpha, y gamma.
```c
typedef struct { 
float Q[ROW_NUM][ACT_NUM]; // tabla Q 
float epsilon; // tasa de exploración 
float alpha; // tasa de aprendizaje 
float gamma; // factor de descuento 
} Q_Agent;

Q_Agent agent;

// definición de funciones 
void q_agent_init(Q_Agent *agent); 
int q_agent_select_action(Q_Agent *agent, int state); 
void q_agent_update(Q_Agent *agent, int state, int action, int reward, int next_state); 
void mover_servos(int servo1_position, int servo2_position); 
int encoder_signal(); // simula la señal del encoder 
void print_q_matrix(Q_Agent *agent); // Nueva función para imprimir la matriz Q
```
* Funciones: Inicialización del Agente: Inicializa la tabla Q con ceros y establece los parámetros de aprendizaje del algoritmo.
```c
void q_agent_init(Q_Agent *agent) { 
  for (int s = 0; s < ROW_NUM; s++) { 
    for (int a = 0; a < ACT_NUM; a++) { 
        agent->Q[s][a] = 0; // Inicializa la tabla Q en ceros 
    } 
  } 
  agent->epsilon = 0.1; // Tasa de exploración 
  agent->alpha = 0.1;   // Tasa de aprendizaje 
  agent->gamma = 0.9;   // Factor de descuento 
}
```
* Selección de Acción: Selecciona una acción basándose en un enfoque de exploración-explotación. Utiliza un valor aleatorio para decidir si se explorará (escoger una acción al azar) o se explotará (elegir la acción con el mejor valor Q conocido).
```c
int q_agent_select_action(Q_Agent *agent, int state) { 
   if (((float)rand() / RAND_MAX) < agent->epsilon) { 
     return rand() % ACT_NUM; // Exploración 
   } else { 
       float max_q = agent->Q[state][0]; 
       int action = 0; 
       for (int a = 1; a < ACT_NUM; a++) { 
            if (agent->Q[state][a] > max_q) { 
               max_q = agent->Q[state][a]; 
               action = a; 
            } 
       } 
       return action; // Retorna la mejor acción 
     } 
}
```
* Actualización de la Tabla Q: Actualiza la tabla Q utilizando la fórmula de Q-Learning, que incorpora la recompensa recibida y el valor máximo del próximo estado.
```c
void q_agent_update(Q_Agent *agent, int state, int action, int reward, int next_state) { 
    float old_q = agent->Q[state][action]; 
    float max_q_next = agent->Q[next_state][0];
    for (int a = 1; a < ACT_NUM; a++) {
       if (agent->Q[next_state][a] > max_q_next) {
         max_q_next = agent->Q[next_state][a];`
       }
    }
    // Actualización de Q`
    agent->Q[state][action] = old_q + agent->alpha * (reward + agent->gamma * max_q_next - old_q);
}
```
* Control de servos
```c
void mover_servos(int servo1_position, int servo2_position) { 
   printf("Servo 1 se mueve a: %d grados, Servo 2 se mueve a: %d grados\n", servo1_position, servo2_position); 
}
```

Función que simula el movimiento de los servos, imprimiendo la posición a la que se mueven. Este lugar debería ser reemplazado con el código real para controlar los servos.

* Simulación de la Señal del Encoder
```c
int encoder_signal() { 
  return rand() % 10; // Simula la señal del encoder, retorna un valor de recompensa 
}
```
Se simula el retorno de la señal del encoder. Aquí se debería implementar el código real que lee el encoder para calcular las recompensas basadas en el movimiento real del robot.

* Función Principal app_main: Inicializa el agente Q y ejecuta un bucle infinito donde se selecciona una acción, se controlan los servos según la acción elegida, se simula la señal del encoder, y se actualiza la tabla Q. Además, se simula el avance entre estados.
```c
void app_main() { 
 q_agent_init(&agent); // Inicializa el agente Q

 int current_state = 0; // Define un estado inicial
 while (1) {
    int action = q_agent_select_action(&agent, current_state);
    
    // Calcular la nueva posición de los servos basado en la acción seleccionada
    int servo1_position = (action % 2 == 0) ? 30 : 0; // Acción para el servo 1
    int servo2_position = (action / 2) * 30; // Acción para el servo 2

    mover_servos(servo1_position, servo2_position);

    // Simular la señal del encoder
    int reward = encoder_signal();
    int next_state = current_state + 1; // Simula cambio de estado

    q_agent_update(&agent, current_state, action, reward, next_state);
    current_state = next_state % ROW_NUM; // Simula el ciclo de estados
    vTaskDelay(pdMS_TO_TICKS(1000)); // Espera 1 segundo entre ciclo y ciclo
 }
}
```

# Semana del 11/11
* Se realizaron las pruebas físicas del código de los encoders para validar que el código realizado funciona como debe.
* Se realizo la prueba de la generación de la red WiFi por parte del ESP32 y de la conexión de dispositivos a la misma.
* Se grabó un video demostrando como funcionan los encoders y como detectan la interrupción en sus sensores. (A adjuntar en próximo informe)
* Se desarrolló el código para que los encoders colocados en cuadratura puedan detectar la dirección de movimiento (hacia delante o atrás) del robot crawler.

**encoder.h**

Para detectar el estado del movimiento, se definió la siguiente estructura:
```c
typedef enum {
    DIRECTION_STOPPED = 0,     // Sin movimiento
    DIRECTION_FORWARD = 1,     // Movimiento hacia adelante
    DIRECTION_BACKWARD = -1    // Movimiento hacia atrás
} direction_t;
```

Además, se modificó la estructura encargada de almacenar la información de cada encoder para agregar el momento del último pulso detectado.
```c
typedef struct {
    int pin_out;               // Pin de salida con interrupción
    volatile int32_t count;    // Contador de pulsos
    volatile int64_t last_pulse_time;  // Marca de tiempo del último pulso
} encoder_t;
```

**encoder.c**
Se modificó a gran escala el código del gestor de interrupciones para que, al momento de detectar una interrupción en un encoder, pueda definir el estado en el que se encuentra el crawler.
Además, se agregó una función para retornar la dirección de movimiento actual del crawler. get_movement_direction
```c
static volatile direction_t movement_direction = DIRECTION_STOPPED;
void encoder_isr_handler(void *arg) {
    encoder_t *encoder = (encoder_t *)arg;
    int64_t now = esp_timer_get_time();  // Marca de tiempo en microsegundos
    encoder->count++;  // Incrementar el contador de pulsos
    encoder->last_pulse_time = now;

    // Comparar tiempos para determinar la dirección
    if (encoder->pin_out == ENCODER1_OUT) {  // Encoder 1
        encoder1_last_time = now;
        if (encoder1_last_time > encoder2_last_time) {
            movement_direction = DIRECTION_FORWARD;
        } else if (encoder1_last_time < encoder2_last_time) {
            movement_direction = DIRECTION_BACKWARD;
        }
    } else if (encoder->pin_out == ENCODER2_OUT) {  // Encoder 2
        encoder2_last_time = now;
        if (encoder2_last_time > encoder1_last_time) {
            movement_direction = DIRECTION_BACKWARD;
        } else if (encoder2_last_time < encoder1_last_time) {
            movement_direction = DIRECTION_FORWARD;
        }
    }
}
direction_t get_movement_direction() {
    return movement_direction;
}
```
***
# Semana del 18/11
* Tras un largo análisis se decide utilizar la representación de las matrices en el Agente Q como matrices bidimensionales en lugar de tridimensionales, donde cada fila que representa un estado se condice con la posición de un par de servos, por ejemplo, el estado A = (servo1=0, servo2=0).
```c
typedef struct {
    float Q[NUM_ESTADOS][NUM_ESTADOS]; // Matriz Q para estados y transiciones
    float R[NUM_ESTADOS][NUM_ESTADOS]; // Matriz R para recompensas
    float epsilon; // Tasa de exploración
    float alpha;   // Tasa de aprendizaje
    float gamma;   // Factor de descuento
} Q_Agent;
```
* Se presentan problemas de movimiento de los servos
    Finalmente los problemas surgen de estar trabajando y modificando distintas ramas de código, lo que llevaba a comportamientos no esperados, como movimientos de servos que no eran los indicados por el ESP. Se trata de los #define en servo.h, que tienene efecto sobre las señales PWM que los servomotores manejan para su movimiento. Los valores correctos quedaron:
```c
// Definiciones de pulsos para el hombro y el codo
#define SHOULDER_MAX_PULSE 800
#define SHOULDER_MID_PULSE 650
#define SHOULDER_MIN_PULSE 400

#define ELBOW_MAX_PULSE 2100
#define ELBOW_MID_PULSE 1800
#define ELBOW_MIN_PULSE 1400
```

***
# Semana del 25/11
* Se presentan problemas de ejecución al ejecutar el Q-learning junto a la creación del Access Point. El programa a veces funciona y a veces no, no podemos detectar donde está el problema. 
* Se evalúa la posibilidad de utilizar los hilos para funciones diferentes (no funcionó).
* Como si fuera por acto del diablo, al acercarnos a la entrega se nos siguen sumando nuevos problemas, como son el malfuncionamiento de los encoders y la rotura de algunas partes del hardware (servos y eje de las ruedas)
* Originalmente el modelo de rueda con el que trabajamos está diseñado para utilizarse con motores y cajas reductoras, por lo que no se encuentran disponibles ejes estándar a la venta. Tuvimos que buscar varias opciones que encajen con el orificio del eje de las ruedas y al mismo tiempo permitan el movimiento fluido del robot.
* Se compró un nuevo servo (que no funcionó), pero la cátedra nos proveyó de 2 nuevos servos para poder continuar trabajando correctamente 💪.
* Finalmente se pudieron arreglar los problemas de hardware luego de un exhaustivo trabajo en equipo.

***
# Semana del 02/12
* Finalmente se encuentra el mayor problema en la ejecución del programa, se trata de un error en la alimentación de los encoders que genera muchísimas interrupciones por cada interrupción (del orden de las 60000 😬) y desencadenaba en otros problemas de funcionamiento. Esto se solucionó conectando correctamente el Step-Down de 5v -> 3v, conectandolo de la siguiente manera:
   -AVCC -> 5v
   -ASCL -> out encoder1
   -ASDA -> out encoder2
   -AGND -> GND
   -BVCC -> 3v
   -BSCL -> in esp_encoder1
   -BSDA -> in esp_encoder2
   -BGND -> GND
* Se terminan de optimizar los procesos del sistema  (mover_servos, q_learning)
* Se elimina el hilo por cuestiones de rendimientos
* Se realizan los test unitarios correspondientes
* Se retoca la parte front de la interfaz web para que sea mas agradable e intuitivo.
* Se limpia el código (eliminan comentarios y funciones innecesarias, se indenta el código...)

***
# Semana del 09/12
* Se realizan las últimas pruebas de funcionamiento del sistema para verificar que todo funcione correctamente antes de la entrega del informe y la presentación.
* Se toman fotos y realizan videos y capturas de pantalla para documentar lo realizado y que queden de respaldo en caso de algun imprevisto en la muestra.
* Se finaliza la última revisión y entrega del informe final del proyecto
* Se realizan algunas modificaciones físicas estéticas para presentar el proyecto lo mejor posible en la exposición final del proyecto.

