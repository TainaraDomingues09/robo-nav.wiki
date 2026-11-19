
# Robô NAV – Desvia Obstáculos

**Autor:** Tainara, Clayton e João  
**Versão:** 1.0  
**Repositório:** [GitHub - robo-nav](https://github.com/TainaraDomingues09/robo-nav)

## Código-fonte

```cpp
/**
 * Robô NAV (desvia obstáculos)
 * @author Tainara, Clayton e João
 * @version 1.0
 * @link https://github.com/TainaraDomingues09/robo-nav
 */

// Sensor ultrassônico
#define echo 11  // Recebe o pulso
#define trig 12  // Envia o pulso

// LED indicador
#define led 13

// Motores
#define M1A 5   // Motor esquerdo
#define M1B 6   // Motor esquerdo
#define M2A 9   // Motor direito
#define M2B 10  // Motor direito

// Variáveis para ajuste de velocidade
int velM1 = 255;  // Velocidade do motor M1 (0 a 255)
int velM2 = 255;  // Velocidade do motor M2 (0 a 255)

void setup() {
    pinMode(led, OUTPUT);
    pinMode(trig, OUTPUT);
    pinMode(echo, INPUT);

    pinMode(M1A, OUTPUT);
    pinMode(M1B, OUTPUT);
    pinMode(M1A, OUTPUT);
    pinMode(M1B, OUTPUT);

    Serial.begin(9600);
}

void loop() {
    // Executa a função ping e armazena a distância
    int distancia = ping();

    Serial.print(distancia);
    Serial.println(" cm");

    // Lógica principal
    if (distancia < 30) {
        digitalWrite(led, HIGH);

        parar();
        delay(1000);

        direita();
        delay(300);

    } else {
        digitalWrite(led, LOW);
        frente();
    }

    delay(60);
}

// Função para ler o sensor e retornar a distância em cm
int ping() {
    digitalWrite(trig, LOW);
    delayMicroseconds(2);

    digitalWrite(trig, HIGH);
    delayMicroseconds(10);
    digitalWrite(trig, LOW);

    long duracao = pulseIn(echo, HIGH);
    int distancia = duracao / 58.0;

    return distancia;
}

// Função para mover o robô para frente
void frente() {
    analogWrite(M1A, velM1);
    analogWrite(M1B, 0);

    analogWrite(M2A, velM2);
    analogWrite(M2B, 0);
}

// Função para mover o robô de ré
void re() {
    analogWrite(M1B, velM1);
    analogWrite(M1A, 0);

    analogWrite(M2B, velM2);
    analogWrite(M2A, 0);
}

// Função para girar o robô no sentido horário (direita)
void direita() {
    analogWrite(M1B, velM1);
    analogWrite(M1A, 0);

    analogWrite(M2A, velM2);
    analogWrite(M2B, 0);
}

// Função para girar o robô no sentido anti-horário (esquerda)
void esquerda() {
    analogWrite(M1A, velM1);
    analogWrite(M1B, 0);

    analogWrite(M2B, velM2);
    analogWrite(M2A, 0);
}

// Função para parar o robô
void parar() {
    analogWrite(M1A, 0);
    analogWrite(M1B, 0);

    analogWrite(M2A, 0);
    analogWrite(M2B, 0);
}
```
