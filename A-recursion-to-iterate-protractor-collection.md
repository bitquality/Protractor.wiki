`                   
                            findUiElement: function (locatorOrder, jsonUiIdentifiers) {
                            return new Promise((resolve, reject) => {
                                 console.log('***********************************Step:Start*******************************');

                                browser.sleep(2000);
                                var bSuccess = false;

                                var elements = {};
                                var identifierTypes = ['tagName', 'id', 'name', 'partialLinkText', 'linkText', 'cssSelector', 'className', 'xpath', 'type'];
                                var tagNameValue = jsonUiIdentifiers.hasOwnPropertyCI('tagName') ? jsonUiIdentifiers.getProp('tagName') : '';

                                //lets get elements by tagname in any case ?
                                var tagNameElements = [];
                                // Get  date and time before fetching tag elements
                                var now = new Date();
                                console.log(now.getHours() + ":" + now.getMinutes() + ":" + now.getSeconds() + ":" + now.getMilliseconds());

                                //console.log('........pushed.........'+text);
                                //tagNameElements.push(uiElement);
                                //now = new Date();
                                //console.log(now.getHours() + ":" + now.getMinutes() + ":" + now.getSeconds() + ":" + now.getMilliseconds());

                                //find elements by tag name when the locators to use are 
                                if (locatorOrder.length > 0 && locatorOrder.indexOf('tagName') > -1) {
                                    findUiElementByTagName(jsonUiIdentifiers.hasOwnPropertyCI('tagName') ? jsonUiIdentifiers.getProp('tagName') : '').then(function success(uiElements) {
                                        console.log('No.of elements with tagName: ' + uiElements.length);
                                        //for (let el of arr) {
                                        //for (let uiElement of uiElements) {
                                        console.log(' ????????????? ');
                                        return resolve(filterUiElementsPreProcessor(uiElements, 0, locatorOrder, jsonUiIdentifiers));
                                        /*
                                        uiElements.forEach(function(prevElement, uiElement) {
                                            uiElement.getTagName().then(function(text){
                                                console.log('bSuccess? '  + bSuccess);
                                                filterByLocatorOrder(uiElement,locatorOrder,jsonUiIdentifiers).then(function(success){
                                                    console.log('Search success? '+ success);
                                                    if(success){
                                                        bSuccess=true;
                                                        return resolve(uiElement);
                                                    }
                                                })
                                                .catch(
                                                    // Log the rejection reason
                                                (reason) => {
                                                        console.log('Handle rejected promise ('+reason+') here.');                         
                                                });
                                            });
                                        });
                                        */

                                    });
                                }
                                else {
                                    findByLocatorOrder(locatorOrder, jsonUiIdentifiers).then(function (success) {
                                        console.log('search success? ' + success);
                                        return resolve(success);

                                    })
                                        .catch(
                                        // Log the rejection reason
                                        (reason) => {
                                            console.log('Handle rejected promise2 (' + reason + ') here.');
                                        });
                                }

                            });
                        },`



`

                                                                filterUiElementsPreProcessor = function (uiElements, index, locatorOrder, jsonUiIdentifiers) {
                                                                    console.log('filterUiElementsPreProcessor called with ' + 'index ' + index + ' ,length ' + uiElements.length+'#####################');
                                                                    if (index >= uiElements.length) {
                                                                        return;
                                                                    }
                                                                    return uiElements[index].getTagName()
                                                                        .then(function (text) {
                                                                            console.log('filter element '+index+' .....................................');
                                                                            return filterByLocatorOrder(uiElements[index], locatorOrder, 0, jsonUiIdentifiers).then(function (success) {
                                                                                console.log('Search success? ' + success);
                                                                                if (success) {
                                                                                    console.log('success');
                                                                                    return uiElements[index];
                                                                                }
                                                                                else {
                                                                                    console.log('not success');
                                                                                    return filterUiElementsPreProcessor(uiElements, index + 1, locatorOrder, jsonUiIdentifiers);
                                                                                }
                                                                            })
                                                                                .catch(
                                                                                // Log the rejection reason
                                                                                (reason) => {
                                                                                    console.log('Handle rejected promise (' + reason + ') here.');
                                                                                });
                                                                        });

                                                                }`



                                                                filterByLocatorOrder=function (uiElement, locatorOrder, index, jsonUiIdentifiers) {

                                                                    console.log('filterByLocatorOrder called..................');
                                                                    if (!( index < locatorOrder.length )) {

                                                                        console.log('length exceeded.returning to next ');
                                                                        return new Promise(function (resolve, reject) {
                                                                                resolve(false);           
                                                                //                reject();
                                                                        });
                                                                    }

                                                                    var locator = locatorOrder[index];

                                                                    if (jsonUiIdentifiers.hasOwnPropertyCI(locator) && jsonUiIdentifiers[locator] !== '' && jsonUiIdentifiers[locator] !== 'undefined') {
                                                                        console.log("Trying to filter by locator : " + locator + ",with: " + jsonUiIdentifiers[locator] + ' ,index:' + index);//+ expect(uiElement.getAttribute('name')).not.toBe('undefined'));

                                                                        if (locator === 'name') {
                                                                            uiElement.getAttribute('name').then(function (nameText) {
                                                                                if (nameText === jsonUiIdentifiers[locator]) {
                                                                                    console.log('name found: ' + nameText);
                                                                                    return true;
                                                                                }
                                                                                else
                                                                                    return filterByLocatorOrder(uiElement, locatorOrder, index + 1, jsonUiIdentifiers);
                                                                            });
                                                                        }
                                                                        else if (locator === 'type') {
                                                                            return uiElement.getAttribute('type').then(function (typeText) {
                                                                                if (typeText === jsonUiIdentifiers[locator]) {
                                                                                    console.log('type found: ' + typeText);
                                                                                    return true;
                                                                                }
                                                                                else
                                                                                    return filterByLocatorOrder(uiElement, locatorOrder, index + 1, jsonUiIdentifiers);
                                                                            });
                                                                        }
                                                                        else if (locator === 'partialLinkText') {
                                                                            if (jsonUiIdentifiers[locator] !== undefined || (jsonUiIdentifiers[locator] !== '')) {
                                                                                console.log('find by partialLinkText');
                                                                                return uiElement.getText().then(function (partialLinkText) {
                                                                                    console.log('partialLinkText of element is:' + partialLinkText);
                                                                                    if (partialLinkText === jsonUiIdentifiers[locator]) {
                                                                                        console.log('partialLinkText found: ' + partialLinkText + ',,,,,,,returning,,,,,,,,,');
                                                                                        return true;
                                                                                    }
                                                                                    else {
                                                                                        return filterByLocatorOrder(uiElement, locatorOrder, index + 1, jsonUiIdentifiers);
                                                                                    }
                                                                                });
                                                                            }
                                                                        }
                                                                        else{
                                                                        console.log('Not handling the locator: '+ locator+' ,will continue with next locator at index:'+(index + 1));
                                                                        return filterByLocatorOrder(uiElement, locatorOrder, index + 1, jsonUiIdentifiers);
                                                                        }

                                                                    }
                                                                    else{
                                                                    console.log(locator+ ' is not a valid locator to filter by or user has not specified a value for it '+' ,will continue with next locator at index:'+(index + 1));
                                                                    return filterByLocatorOrder(uiElement, locatorOrder, index + 1, jsonUiIdentifiers);
                                                                    }

                                                                }

