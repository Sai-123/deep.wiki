///<reference path="https://ajax.googleapis.com/ajax/libs/angularjs/1.5.5/angular.min.js" />

var myApp = angular.module("myModule", []);

myApp.controller("firstController", function ($scope, $location) {
    $scope.memberSearch = function () {
        $location.url = "~/MemberSeacrh.htm";
    };
});