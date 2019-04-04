```
 let validateDetails = function (entityId) {
        $.ajax({
            type: "Get",
            url: "@Context.Request.ApplicationPath" + "/ValidateEntities?entityId=" + encodeURIComponent(entityId) + "&env=" + @WebDashboardUtilities.GetEnvironment(Context),
            contentType: "application/json; charset=utf-8",
            success: function(data) {
                alert(data);
            },
            failure: function(errMsg) {
                alert(errMsg);
            } ,
            error: function (errMsg) {
                alert(JSON.stringify(errMsg));
            }
        });
    }
```