# BlueOS для Redmi 13C (gale/gust)

Неофициальная сборка [BlueOS](https://github.com/m89wppy/BlueOS) от m89wppy на базе LineageOS 24.0.
Только для gale/gust. Нужен разблокированный загрузчик. Всё на свой риск.

## Установка
1. Требования к стоковой прошивке(требуеться HyperOS 2 уровня OS2.0.209.0.VGPMIXM или другая совместимая версия на ядре 6.6): https://wiki.lineageos.org/devices/gale/variant1/
2. Скачайте файлы из Releases,platform-tools, сохраните данные своего телефона.
3. Перезагружаемся в fastboot и прописываем:

       fastboot flash lk lk.img
       fastboot flash boot boot.img
       fastboot reboot bootloader
       fastboot flash vendor_boot vendor_boot.img

4. Перезагружаемся в Recovery (громкость вверх + питание), делаем Factory reset.
5. Apply update, Apply from ADB: adb sideload BlueOS-1.1.1-gale-20261225-signed.zip
6.  Установка GApps (по желанию)
   После завершения установки прошивки рекавери предложит перезагрузиться для установки дополнительных пакетов:

   Yes — если хотите установить Google-сервисы.
   
   No — если хотите оставить чистую прошивку без GApps.

   
   После перезагрузки в рекавери снова выберите Apply update -> Apply from ADB и выполните:
   adb -d sideload gapps.zip
   
   Eсли при установке GApps появится предупреждение Signature verification failed, подтвердите установку нажатием Yes (при условии, что пакет скачан из доверенного источника).
   
   GApps необходимо устанавливать до первой загрузки системы.
   
 7. Перезагружаемся в систему


## Сборка
Манифесты в local_manifests. Инструкция: https://github.com/m89wppy/BlueOS/blob/main/docs/BUILDING.ru.md
Нужно исправление LineageParts ec1dbfb9 из ветки lineage-24.0(мне помогло это). Если выйдет другая ошибка, есть неиронки, они вам помогут.

## Благодарности
m89wppy (BlueOS), LineageOS, TheMuppets, Claude(огромная помошь в сборке).
