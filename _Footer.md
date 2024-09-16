from machine import Pin, Timer
import time

# Configuración de pines
sensor_pin = Pin(14, Pin.IN)  # Pin para el sensor de flujo
rele_pin = Pin(12, Pin.OUT)    # Pin para el relé que controla la bomba

# Variables
agua_total = 0  # Litros de agua total
pulsos_por_litro = 450  # Pulsos por litro para el YF-S201
pulsos = 0
bomba_activada = False
tiempo_sin_pulsos = 0  # Temporizador para detectar la falta de pulsos

# Función para manejar la interrupción del sensor
def contar_pulsos(pin):
    global pulsos, bomba_activada, tiempo_sin_pulsos
    pulsos += 1
    tiempo_sin_pulsos = 0  # Reinicia el contador de tiempo sin pulsos

    # Activar la bomba al primer pulso
    if not bomba_activada:
        print("Activando la bomba.")
        rele_pin.on()  # Activa la bomba
        bomba_activada = True

# Configura la interrupción para el sensor
sensor_pin.irq(trigger=Pin.IRQ_RISING, handler=contar_pulsos)

# Función principal
def main():
    global agua_total, pulsos, bomba_activada, tiempo_sin_pulsos

    while True:
        # Espera un segundo
        time.sleep(1)

        # Calcula el total de litros
        litros = pulsos / pulsos_por_litro
        agua_total += litros
        pulsos = 0  # Resetea los pulsos

        print(f"Agua total: {agua_total:.2f} L")

        # Verifica si se ha superado el límite de 2L
        if agua_total >= 2:
            print("Desactivando la bomba por límite de volumen.")
            rele_pin.off()  # Desactiva la bomba
            bomba_activada = False  # Reinicia el estado de la bomba
            agua_total = 0  # Resetea el conteo

        # Manejo del tiempo sin pulsos
        if bomba_activada:
            tiempo_sin_pulsos += 1  # Incrementa el tiempo sin pulsos
            if tiempo_sin_pulsos >= 5:  # Si no hay pulsos por 5 segundos
                print("Desactivando la bomba por falta de flujo.")
                rele_pin.off()  # Desactiva la bomba
                bomba_activada = False  # Reinicia el estado de la bomba
                agua_total = 0  # Resetea el conteo

if _name_ == "_main_":
    main()