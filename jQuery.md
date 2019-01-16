# Jquery
[Back Home](https://github.com/hellcy/Scanner/wiki)

### Add jquery into cshtml file, include all jquery script in a @section. So that it can be recognized as a code script, not html.
```
@section Scripts {
        <script type="text/javascript">
            $('#submit').click(
               function () {
                    $("#code").submit();
                });
       </script>
    }
```


### Remove all table rows except the headings

`                $('#data').find("tr:gt(0)").remove(); //remove all table rows except the headings
`
### trigger an event whenever the user wants to paste data or enter input 

`            $('#ID').on('paste input', function () {}
`

## jQuery context menu plugin
[plugin website](https://swisnl.github.io/jQuery-contextMenu//)
This is a jQuery plugin which you can install via Nuget package installer. It will help you to create a right-clicked menu.


[Back Home](https://github.com/hellcy/Scanner/wiki)