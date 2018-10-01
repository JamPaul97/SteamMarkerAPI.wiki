# Search Class
Basic usage of Search class.
```vb
    Dim NewResult as New Search(0,1,Games.Rust)
```
## Results
The NewResult object that will occur is a Search Class with Search.Results loaded.
Results is a list and thought you must use is as one.
For example
```vb
For i As Integer = 0 To NewResult.Results.Count - 1
   Console.WriteLine(NewResult.Results(i).name)
Next
```   
```vb         
For Each item In NewResult.Results
   Console.WriteLine(item.name)
Next
```
Results have those Properties you can read.

* Property background_color As Color
* Property commodity As Integer
* Property hash_name As String
* Property icon_url As String
* Property icon_url_large As String
* Property image As Image
* Property image_large As Image
* Property market_marketable_restriction As Integer
* Property market_tradeabe_restriction As Integer
* Property marketable As Integer
* Property name_color As Color
* Property sell_listings As Integer
* Property tradeable As Integer
* Property type As String
* Property sell_price As Both the bellow
   * Property Text As String
   * Property Value As Integer