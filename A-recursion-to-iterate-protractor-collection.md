
filterUiElementsPreProcessor=function (uiElements,index,locatorOrder,jsonUiIdentifiers) {
    console.log('filterByPreProcess '+'index '+ index +' ,length '+uiElements.length);
    if (index >= uiElements.length) {
        return;
    }
    return uiElements[index].getTagName()
        .then(function(text){
            return filterByLocatorOrder(uiElements[index],locatorOrder,0,jsonUiIdentifiers).then(function(success){
                console.log('Search success? '+ success);
                if(success){
                    console.log('success');
                    return uiElements[index];
                }
                else{
                    console.log('not success');
                    return filterUiElementsPreProcessor(uiElements,index+1,locatorOrder,jsonUiIdentifiers);
                }
            })
            .catch(
                // Log the rejection reason
            (reason) => {
                    console.log('Handle rejected promise ('+reason+') here.');                         
            });
        });
          
}

  function filterByLocatorOrder(uiElement,locatorOrder,index,jsonUiIdentifiers){

            if (index >= locatorOrder.length) {
                return false;
            }

            var key = locatorOrder[index];

            if (jsonUiIdentifiers.hasOwnPropertyCI(key) && jsonUiIdentifiers[key] !== '' && jsonUiIdentifiers[key] !== 'undefined') {
                console.log("filterByLocatorOrder called for " + key+ " ..->.with. "+ jsonUiIdentifiers[key]+' index'+index);//+ expect(uiElement.getAttribute('name')).not.toBe('undefined'));

                if (key === 'name') {
                    uiElement.getAttribute('name').then(function(nameText){
                        if(nameText===jsonUiIdentifiers[key]){
                            console.log('name found: ' + nameText);
                            return true;
                        }
                        else
                         return filterByLocatorOrder(uiElement,locatorOrder,index+1,jsonUiIdentifiers);
                    });
                }
                else if (key === 'type') {
                    uiElement.getAttribute('type').then(function(typeText){
                        if(typeText===jsonUiIdentifiers[key]){
                            console.log('type found: ' + typeText);
                            return true;
                        }
                        else
                           return filterByLocatorOrder(uiElement,locatorOrder,index+1,jsonUiIdentifiers);
                    });
                }
                else if (key === 'partialLinkText') {

                        return uiElement.getText().then(function(partialLinkText){
                            console.log('partialLinkText of element is:' + partialLinkText);
                            if(partialLinkText===jsonUiIdentifiers[key]){
                                console.log('partialLinkText found: ' + partialLinkText+',,,,,,,returning,,,,,,,,,');
                                return true;
                            }
                            else
                            {
                                return filterByLocatorOrder(uiElement,locatorOrder,index+1,jsonUiIdentifiers);        
                            }
                        });
                }
                else
                    return filterByLocatorOrder(uiElement,locatorOrder,index+1,jsonUiIdentifiers);
               
            }
        return false;
    //});
}

