Welcome to the bb_project wiki!

![image](https://user-images.githubusercontent.com/13577066/198890674-715f42e7-b1a9-4ce4-9e55-542df03cca4a.png)

Проект по созданию робо-шара. Мобильная платформа помещается внутрь шарообразной оболочки и толкает её. Т.к. робот внутри с омниколёсами, то шар может перемещаться в любом направлении (всенаправленный)

- В платформе используются [[ДПТ](https://aliexpress.ru/item/32966475558.html?spm=a2g0s.9042311.0.0.27424c4dTAVrdP)](https://aliexpress.ru/item/32966475558.html?spm=a2g0s.9042311.0.0.27424c4dTAVrdP) со встроенными датчиками вращения (оптические энкодеры 1000 тиков на оборот).

Основные характеристики двигателей

Номинальное напряжение	12 В
Коэффициент редуктора	1:27
Разрешение энкодера	500
Rated current	3 A
Stall current	7 A

- [[Колёса](https://aliexpress.ru/item/32944892463.html?spm=a2g0o.productlist.0.0.2af044a2reCWox&algo_pvid=ed7e1e0c-f34e-4549-a6df-6152c8292dc4&algo_expid=ed7e1e0c-f34e-4549-a6df-6152c8292dc4-26&btsid=fe606a04-0aec-413d-965f-b56420586fb7&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_55)](https://aliexpress.ru/item/32944892463.html?spm=a2g0o.productlist.0.0.2af044a2reCWox&algo_pvid=ed7e1e0c-f34e-4549-a6df-6152c8292dc4&algo_expid=ed7e1e0c-f34e-4549-a6df-6152c8292dc4-26&btsid=fe606a04-0aec-413d-965f-b56420586fb7&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_55) были выбраны с диаметром 100 мм
- Для управление двигателями была разработана [[плата](https://drive.google.com/file/d/11sik0EoG13rppck8RFOlWxaolibLCxJJ/view)](https://drive.google.com/file/d/11sik0EoG13rppck8RFOlWxaolibLCxJJ/view) драйвера на базе транзисторной мостовой схемы.
- Формирование системы управления осуществляется с помощью платы [[STM32F767ZI Nucleo](https://os.mbed.com/platforms/ST-Nucleo-F767ZI/)](https://os.mbed.com/platforms/ST-Nucleo-F767ZI/)

Архитектура
[Ссылка](https://drive.google.com/file/d/16SatMSrHlzjaHWRtfHEhbBIQsxKMGxFP/view)
