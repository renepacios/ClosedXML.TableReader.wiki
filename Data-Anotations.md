
Title columns used to more complex that *Number, Name or ADate* and might not match with our properties name conventions. In this case can use DataAnnotations to pair column with object field. 

For example, next Excel shows a new column with title *Birthday date*

![](https://github.com/rene15009/ClosedXML.TableReader/blob/master/docs/images/DataAnotations.png?raw=true)

We pair with field using standard DisplayName Annotation 
```csharp 

  public class SimpleTable
    {
        public int Number { get; set; } 

        public string Name { get; set; }

        [DisplayName("Birthday date")]
        public DateTime ADate { get; set; }

    }
```
  <br>
