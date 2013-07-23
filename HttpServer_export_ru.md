
## page

### header - содержимое тайла
* _idx

**Страница доступна, только при наличии подпапки header**

### компоненты
* _idx - задаёт порядок отображения компонент на странице. Значение по умолчанию = 9999
* _class, _style - значения копируются в атрибуты class и style контейнера для компоненты

### var - отображает значение переменной в виде строки
* _format - формат отображения переменной. Описание [MSDN](http://msdn.microsoft.com/ru-ru/library/b1csw23d.aspx)

### button - write only булева переменная, true  - при нажатой кнопке и false при отпущенной
* _text - надпись для кнопки

### checkbox - галочка
* _readonly - если равно true, компонент не реагирует на нажатия
возможные значения _class = fg_red, fg_green или fg_blue

### range - позволяет установить значение из заданного диапазона
* _min - минимальное значение
* _max - максимальное значение
* _readonly

### link - ссылка
value - URL
* _text - подпись

### img - изображение
value - путь к файлу
### colorpicker - RGB цвет

### dygraph - график
value - путь к .csv файлу
* _options - [опции](http://dygraphs.com/options.html)
пример: {"title": "Temperature", "ylabel": "°C"}