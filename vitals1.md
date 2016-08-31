var t = [];
var d = [];
var v = [];
 d.push(vm.vitals.datePerformed[0]);
angular.forEach(vm.vitals.vitalSets, function (vital) {
 if (vital.values[0] != '') {
 v.push(vital.id);
 t.push({ id: vital.id, datePerformed: vm.vitals.datePerformed[0] });
 }
 })
function checkedDate(ent, date, index) {
 if (ent.target.checked) {
 d.push(date);
 angular.forEach(v, function (vitalId) {
 t.push({ id: vitalId, datePerformed: date });
 })
 }
 else {
 linqToFindObjectWithDateRemoveInd
 linqToFindObjectWithDateRemoveInt
 }
 }
function checkedVital(ent,id) {
 if (ent.target.checked) {
 v.push(id);
 angular.forEach(d, function (date) {
 t.push({ id: id, datePerformed: date });
 })
 }
 else {
 linqToFindObjectWithVitalRemoveInv
 linqToFindObjectWithVitalRemoveInt
 }
 }
