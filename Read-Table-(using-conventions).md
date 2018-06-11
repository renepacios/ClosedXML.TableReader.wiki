By default, library read table from first column and row used and assume that columns titles are in first row. 
For this sample we have next Excel table:

![](https://github.com/rene15009/ClosedXML.TableReader/blob/master/docs/images/SimpleTable.png?raw=true)

We define this VO class:
```csharp 

  public class SimpleTable
    {
        public int Number { get; set; } 

        public string Name { get; set; }

        public DateTime ADate { get; set; }

    }
```
And we could read table
```csharp 
  byte[] file = System.IO.File.ReadAllBytes([ExcelPath])

            var wb = new ClosedXML.Excel.XLWorkbook(new MemoryStream(file));

            IEnumerable<SimpleTable> data = wb.ReadTable<SimpleTable>(1); // indicate excel sheet
```
>We have to indicate number of sheet where is the table. (First Excel document sheet is number 1)  


