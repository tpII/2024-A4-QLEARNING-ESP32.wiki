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

