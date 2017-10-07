Welcome to the sb-udemy wiki!

git remote add origin git@github.com:chimerarocks/sb-udemy.git && git checkout -b [name] && git branch -d master && git push origin [name]


Getting index

text = []
for (i = 7; i < 14; i++) { text.push(document.querySelectorAll('h2')[i].innerText) }
String.prototype.replaceAll = function(search, replacement) {
  var target = this;
return target.replace(new RegExp(search, 'g'), replacement);
};
text.forEach(function(v) { console.log(`* [${v}](#${v.toLowerCase().replaceAll('-', '').replaceAll(' ', '-')})`) } )