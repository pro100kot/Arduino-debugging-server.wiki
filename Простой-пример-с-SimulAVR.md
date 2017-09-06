1. Собрать SimulAVR
2. Собрать GTKWave для визуализации результатов
3. В качестве примера возьмем простой исходник, "мигающий" всеми выводами порта А
```
#ifndef F_CPU
#define F_CPU 16000000UL // 16 MHz clock speed
#endif

#include <avr/io.h>
#include <util/delay.h>

int main(void)
{
  DDRA = 0xFF; //Nakes PORTA as Output
  while(1)
  {
    PORTA = 0xFF; //Turns ON All pins
    _delay_ms(500); // 0.5 second delay
    PORTA= 0x00; //Turns OFF All ping
    _delay_ms(500); // 0.5 second delay
  }
}
```
4. Компиляция: `avr-gcc -g -Wall -O1 -mmcu=atmega128 blink.c -o blink.elf` (-O1 используется потому что функция `_delay_ms` при сборке -O0 работает некорректно)
5. Создадим файл to_trace с единственной строчкой `+ PORTA.PORT`. 
6. Запуск SimulAVR `simulavr -d atmega128 --cpufrequency 16000000 -f blink.elf -c vcd:to_trace:trace_result -m 5000000000` (-m задает время работы симулятора в наносекундах). Возможно перед запуском может потребоваться выполнить `export LD_LIBRARY_PATH=/usr/local/lib/`
7. Результат в GTKWave: `gtkwave trace_result`
![GTKWave](http://144.r.photoshare.ru/01445/00dc9682316564f352a73ffa787a49282f5a80aa.jpg)