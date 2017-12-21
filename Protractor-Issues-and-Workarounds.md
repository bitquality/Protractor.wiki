Issue & Solution:

// close a modal dialog, which causes an ajax view update
modal.closeButton.click();
// expect the ajax view to be updated
expect(element(by.id('viewbox').getText()).toEqual('updated value');
This fails: "Expected 'previous value' to equal 'updated value'." Protractor simply isn't waiting for the actions initiated by the click() to finish before firing the expect().

The solution:

modal.closeButton.click().then(function(){
    expect(element(by.id('viewbox').getText()).toContain('updated value');
});
My tests are now chock full of lines that look like

}).then(function(){
    return x.y.z()
}).then(function(){
    return a.b.c()
}).then(function(){
    return expect(a.b).toBe(q)


Issue & Solution:


Try this,

element.all(by.css('.parent')).all(by.css('.NONEXISTENT'))

orderElements.then(function(orders){
    orders[1].all(by.css('tr')).then(function (orderItems) { //<-Note  the difference
    orderItems[1].$$('td').count().then(function(e) {console.log(e);});
  });
});