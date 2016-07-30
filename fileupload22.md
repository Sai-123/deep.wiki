$scope.buildPDF = function() {
                $http.get('http://some rest service/pdf',{headers: {'AccessKeyId': 'accesskey'}, responseType: 'arraybuffer'})
                    .success(function (data) {
                        var file = new Blob([data], {type: 'application/pdf'});
                        var fileURL = URL.createObjectURL(file);
                        $window.open(fileURL);
                    }
                );
            };






//this trick will generate a temp <a /> tag
var link = document.createElement("a");
link.href = "data:application/pdf;base64,'.$answer->shipping_label_content.'";

//Set properties as you wise
link.download = "SomeName";
link.target = "blank";

//this part will append the anchor tag and remove it after automatic click
document.body.appendChild(link);
link.click();
document.body.removeChild(link);