We can used DataAnnotations to refer columns without titles, in this case we have to use builtin custom annotation **ColumnName**

For Example, for this Excel Table:

![](https://github.com/rene15009/ClosedXML.TableReader/blob/master/docs/images/SimpleTableWithOutTitles.png?raw=true)

We have to modify VO class like that
```csharp 

  public class SimpleTable
    {
        [ColumnName("B")]
        public int Number { get; set; } 

        [ColumnName("C")]
        public string Name { get; set; }

        [ColumnName("D")]
        public DateTime ADate { get; set; }

    }
```
  <br>

**_Don't forget indicate to library that first row isn't a title in ReadOptions_**

```csharp
  var data = wb.ReadTable<SimpleTable>(1,
                new ReadOptions()
                {
                    TitlesInFirstRow = false
                });
```
