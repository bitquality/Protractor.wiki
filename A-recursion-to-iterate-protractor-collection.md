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