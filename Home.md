#define LED_Carro_Verde_1 2
#define LED_Carro_Amarelo_1 3
#define LED_Carro_Vermelho_1 4
#define LED_Pedestre_Verde_1 5
#define LED_Pedestre_Vermelho_1 6
#define LED_Carro_Verde_2 8
#define LED_Carro_Amarelo_2 9
#define LED_Carro_Vermelho_2 10
#define LED_Pedestre_Verde_2 11
#define LED_Pedestre_Vermelho_2 12
void setup()
{pinMode(LED_Carro_Verde_1, OUTPUT);
pinMode(LED_Carro_Amarelo_1, OUTPUT);
pinMode(LED_Carro_Vermelho_1, OUTPUT);
pinMode(LED_Pedestre_Verde_1, OUTPUT);
pinMode(LED_Pedestre_Vermelho_1, OUTPUT);
pinMode(LED_Carro_Verde_2, OUTPUT);
pinMode(LED_Carro_Amarelo_2, OUTPUT);
pinMode(LED_Carro_Vermelho_2, OUTPUT);
pinMode(LED_Pedestre_Verde_2, OUTPUT);
pinMode(LED_Pedestre_Vermelho_2, OUTPUT);
}
void loop()
{digitalWrite(LED_Carro_Verde_1, LOW);
digitalWrite(LED_Carro_Amarelo_1, LOW);
digitalWrite(LED_Carro_Vermelho_1, LOW);
digitalWrite(LED_Pedestre_Verde_1, LOW);
digitalWrite(LED_Pedestre_Vermelho_1, LOW);
digitalWrite(LED_Carro_Verde_2, LOW);
digitalWrite(LED_Carro_Amarelo_2, LOW);
digitalWrite(LED_Carro_Vermelho_2, LOW);
digitalWrite(LED_Pedestre_Verde_2, LOW);
digitalWrite(LED_Pedestre_Vermelho_2, LOW);digitalWrite(LED_Carro_Verde_1, HIGH);
digitalWrite(LED_Carro_Amarelo_1, LOW);
digitalWrite(LED_Carro_Vermelho_1, LOW);
digitalWrite(LED_Pedestre_Verde_1, LOW);
digitalWrite(LED_Pedestre_Vermelho_1, HIGH);
digitalWrite(LED_Carro_Verde_2, LOW);
digitalWrite(LED_Carro_Amarelo_2, LOW);
digitalWrite(LED_Carro_Vermelho_2, HIGH);
digitalWrite(LED_Pedestre_Verde_2, HIGH);
digitalWrite(LED_Pedestre_Vermelho_2, LOW);
delay(5000);
digitalWrite(LED_Carro_Verde_1, LOW);
digitalWrite(LED_Pedestre_Verde_2, LOW);
digitalWrite(LED_Carro_Amarelo_1, HIGH);
for (int i = 1; i <= 3; i++) {
digitalWrite(LED_Pedestre_Vermelho_2, HIGH);
delay(500);
digitalWrite(LED_Pedestre_Vermelho_2, LOW);
delay(500);
}
digitalWrite(LED_Carro_Verde_1, LOW);
digitalWrite(LED_Carro_Amarelo_1, LOW);
digitalWrite(LED_Carro_Vermelho_1, HIGH);
digitalWrite(LED_Pedestre_Verde_1, HIGH);
digitalWrite(LED_Pedestre_Vermelho_1, LOW);
digitalWrite(LED_Carro_Verde_2, HIGH);
digitalWrite(LED_Carro_Amarelo_2, LOW);
digitalWrite(LED_Carro_Vermelho_2, LOW);
digitalWrite(LED_Pedestre_Verde_2, LOW);
digitalWrite(LED_Pedestre_Vermelho_2, HIGH);
delay(5000);
digitalWrite(LED_Carro_Verde_2, LOW);
digitalWrite(LED_Pedestre_Verde_1, LOW);
digitalWrite(LED_Carro_Amarelo_2, HIGH);
for (int i = 1; i <= 3; i++) {
digitalWrite(LED_Pedestre_Vermelho_1, HIGH);
delay(500);
digitalWrite(LED_Pedestre_Vermelho_1, LOW);
delay(500);
}
}
