 function multiSelect(g, q, o, e) { 
        angular.forEach(vm.qes, function (group) { 
            if (group.groupName == g.groupName) 
                angular.forEach(group.questions, function (question) { 
                    if (question.text == q.text) 
                        angular.forEach(question.options, function (option) { 
                            if (option.text == o.text) { 
                                if (e.delegateTarget.checked) 
                                    option.selected = true; 
                                else 
                                    option.selected = false; 
                                } 
                        }); 
                }); 
        }); 
    } 
    function radioClick(g, q, o) { 
        angular.forEach(vm.qes, function (group) { 
            if (group.groupName == g.groupName) 
                angular.forEach(group.questions, function (question) { 
                    if (question.text == q.text) 
                        question.radioValue = o.text; 
                }); 
        }); 
    } 
    function textAnswer(g, q, v) { 
        angular.forEach(vm.qes, function (group) { 
            if (group.groupName == g.groupName) 
                angular.forEach(group.questions, function (question) { 
                    if (question.text == q.text) 
                        question.textValue = v; 
                }); 
        }); 
    } 