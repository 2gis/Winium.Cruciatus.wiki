# Когда всё хорошо
Всё хорошо и классно если ячейки таблицы поддерживают _**GridItemPattern**_, тогда они имеют свойста, отражающие их порядковые номера (и не только):
![](http://pix.academ.org/img/2015/04/14/83c9d530a2ef42773bae75ef431716be.png)
И работать с такой таблицей можно через специальный класс _**Winium.Cruciatus.Elements.DataGrid**_:
```c#
var window = CruciatusFactory.Root.FindElementByUid("WpfTestApplicationMainWindow");
var dataGrid = new DataGrid(window, By.Uid("DataGrid"));

var cell11 = dataGrid.Item(1, 1);
var cellValue = cell11.Text();
```

# Когда всё не очень
Всё не очень, это когда наоборот :) Например вот стандартный DataGrid в WinForms приложении:
![](http://pix.academ.org/img/2015/04/14/40a3c8875425fe9395210e3c91fb9320.png)
И для работы с такой таблицей придется проявлять смекалку, возможно даже написать свой класс, дабы не тянуть рутинные действия в тесты. Работать можно так:
```c#
var window = CruciatusFactory.Root.FindElementByUid("Form1");
var dataGrid = window.FindElementByUid("DataGrid");

const string SecondColumnName = "Name";
var row1 = dataGrid.FindElementByName("Row 1");
var cell11 = row1.FindElementByName(SecondColumnName + " Row 1");
var cellValue = cell11.Text();
```