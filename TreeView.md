//-----------App.js---------------------
(function(){
	'use Strict'

	var app = angular.module('simpleApp',  ["kendo.directives"]);

	app.component('treeView', {
		template: function() {
			return ['<h1>{{vm.title}}</h1>',
				'<span ng-show="vm.dataSource[0].id">',
				'<kendo-tree-view ng-attr-id="{{vm.treeViewId}}" k-data-source="vm.dataSource" k-options="vm.treeviewOptions"></kendo-tree-view>',
				'</span>',
				'<button ng-click="vm.addItem()">Add</button>'
			].join(' ');
		},
		controller: MainController,
		controllerAs: 'vm'
	});

	MainController.$inject = [];

	function MainController() {
		var vm = this;

		vm.treeViewId = 'treeview';
		vm.title = 'TEST Titles';

		vm.dataSource = new kendo.data.ObservableArray([{}]);

		vm.addItem = function() {
			angular.forEach(vm.dataSource, function(o, i, c) {
				if(o.id === 9) {
					vm.dataSource.at(i).append({ id: 5, text: "logo.png", spriteCssClass: "image" });
				}
			});
		};

		//async 
		setTimeout(function() {
			vm.dataSource.empty();
			vm.dataSource.push({
			            id: 2, text: "Kendo UI Project", expanded: true, spriteCssClass: "folder", items: [
			                { id: 3, text: "about.html", spriteCssClass: "html" },
			                { id: 4, text: "index.html", spriteCssClass: "html" },
			                { id: 5, text: "logo.png", spriteCssClass: "image" }
			            ]
			        }, {
			            id: 9, text: "Reports", expanded: true, spriteCssClass: "folder"
			        }, {
			            id: 6, text: "New Web Site", expanded: true, spriteCssClass: "folder", items: [
			                { id: 7, text: "mockup.jpg", spriteCssClass: "image" },
			                { id: 8, text: "Research.pdf", spriteCssClass: "pdf" },
			            ]
			        });
		}, 3000);


		vm.treeviewOptions = {
			checkboxes : {
			    checkChildren : true
			},
			check : onCheck,
			select: onSelect,
			dataTextField : "text",
			loadOnDemand : true
		};

		function onSelect(kendoEvent) {
			console.log(this.dataItem(kendoEvent.node).id);			
		}

		function checkedNodeIds(nodes, checkedNodes) {
		    for (var i = 0; i < nodes.length; i++) {
		        if (nodes[i].checked) {
		            checkedNodes.push(nodes[i].id);
		        }

		        if (nodes[i].hasChildren) {
		            checkedNodeIds(nodes[i].children.view(), checkedNodes);
		        }
		    }
		}

		function onCheck(kendoEvent) {
		    var checkedNodes = [],
		    	treeView = kendoEvent.sender,
		    	message = "";
		    	console.log(kendoEvent);
		    checkedNodeIds(treeView.dataSource.view(), checkedNodes);

		    if (checkedNodes.length > 0) {
		        message = "Selected Interests: " + checkedNodes.join(", ");
		    } else {
		        message = "No Interests Checked.";
		    }
		    console.log(message);

		    this.$angular_scope.$apply(function() { vm.selectedItems = message; });
		}
	}
})();

<!DOCTYPE html>
<html ng-app="simpleApp">
<head>
  <meta charset="utf-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Weather PWA</title>

    <link href="file:///C:/Users/chand_000/Downloads/telerik.kendoui.professional.2016.2.607.trial/examples/content/shared/styles/examples-offline.css" rel="stylesheet">
    <link href="file:///C:/Users/chand_000/Downloads/telerik.kendoui.professional.2016.2.607.trial/styles/kendo.common.min.css" rel="stylesheet">
    <link href="file:///C:/Users/chand_000/Downloads/telerik.kendoui.professional.2016.2.607.trial/styles/kendo.rtl.min.css" rel="stylesheet">
    <link href="file:///C:/Users/chand_000/Downloads/telerik.kendoui.professional.2016.2.607.trial/styles/kendo.default.min.css" rel="stylesheet">

    <script src="file:///C:/Users/chand_000/Downloads/telerik.kendoui.professional.2016.2.607.trial/js/jquery.min.js"></script>
    <script src="file:///C:/Users/chand_000/Downloads/telerik.kendoui.professional.2016.2.607.trial/js/jszip.min.js"></script>
    <script src="js/angular.js"></script>
    <script src="file:///C:/Users/chand_000/Downloads/telerik.kendoui.professional.2016.2.607.trial/js/kendo.all.min.js"></script>
    <script src="file:///C:/Users/chand_000/Downloads/telerik.kendoui.professional.2016.2.607.trial/examples/content/shared/js/console.js"></script>

    <script src="js/app.js"></script>
    <style>
        #treeview .k-sprite {
            background-image: url("file:///C:/Users/chand_000/Downloads/telerik.kendoui.professional.2016.2.607.trial/examples/content/web/treeview/coloricons-sprite.png");
        }

        .rootfolder { background-position: 0 0; }
        .folder     { background-position: 0 -16px; }
        .pdf        { background-position: 0 -32px; }
        .html       { background-position: 0 -48px; }
        .image      { background-position: 0 -64px; }

    </style>
</head>
<body>
  <tree-view></treev-view>
</body>
</html>
