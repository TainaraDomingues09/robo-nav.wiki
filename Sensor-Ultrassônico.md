# Montagem do sensor ultrassônico HC- SR04

O sensor ultrassônico [HC-SR04](https://www.cinestec.com.br/shield-sensor-ultrassom-hc-sr04) funciona exatamente como o sonar de um morcego ou de um submarino: ele mede distâncias emitindo um som que nós não conseguimos ouvir e cronometrando o tempo que o eco demora para voltar.

## Passo a passo de como ele funciona

1. O disparo (Trigger):
O microcontrolador (como um Arduino) manda um sinal elétrico no pino Trig do sensor por um breve instante (10 microssegundos).
2. A onda sonora:
O transmissor emite uma rajada de ultrassom de 40 kHz (frequência muito alta, inaudível para o ouvido humano).
3. A viagem e o reflexo:
Essa onda viaja pelo ar. Se ela bate em algum obstáculo (uma parede, uma caixa, uma pessoa), ela rebate e volta.
4. A recepção (Echo):
O "olho" receptor capta esse som de volta (o eco) e faz o pino Echo do sensor mudar de estado (fica em nível alto / HIGH durante todo o tempo em que o som foi e voltou).
5. O cálculo da distância:
O microcontrolador mede exatamente quanto tempo o pino Echo ficou ligado. Como a velocidade do som no ar é conhecida (aproximadamente \(340 \text{ m/s}\) ou \(0,034 \{ cm/µs}\)), faz-se a conta:
\({Distância}=\frac{\{Tempo}\times \{Velocidade\ do\ som}}{2}\)
(Divide-se por 2 porque o tempo que o som levou inclui a ida até o objeto e a volta até o sensor)

<img width="640" height="283" alt="ROBÔ NAV SENSOR HC-SR04" src="https://github.com/user-attachments/assets/3a41895f-7a18-47c2-95f3-66c3aa180d1c" />

<img width="860" height="658" alt="Captura de tela 2026-11-19 201042" src="https://github.com/user-attachments/assets/2cea2518-d844-45d2-9ea8-049470f4f1e6" />
<img width="400" height="181" alt="Captura de tela 2026-11-19 201121" src="https://github.com/user-attachments/assets/b916deda-3b06-43d0-963d-baa1903b5c21" />

