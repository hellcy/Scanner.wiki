# Jquery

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

