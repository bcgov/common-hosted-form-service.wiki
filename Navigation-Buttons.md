[Home](https://github.com/bcgov/common-hosted-form-service/wiki) > [CHEFS Components](https://github.com/bcgov/common-hosted-form-service/wiki/CHEFS-Components) > [Custom Components](https://github.com/bcgov/common-hosted-form-service/wiki/Custom-components) > [**Navigation Buttons**](https://github.com/bcgov/common-hosted-form-service/wiki/Navigation-Buttons)
***

## Examples
> Try a working example<br>
> [View example](https://submit.digital.gov.bc.ca/app/form/submit?f=3fe31d91-a802-44a4-8215-03110af26470)

> Download this example file and [import](Importing-and-exporting-form-designs) it into your design<br>
> [example_navigation_buttons_schema.json](examples/example_navigation_buttons_schema.json)
***

## Navigation buttons (Tutorial)

Navigation ability can be added to your forms using the ‘Tabs’ component and programming ‘Button’ components to switch those tabs.

![nav1](https://user-images.githubusercontent.com/91633223/203415099-cc0d93df-4a37-4261-90e8-4b6b25d2626e.png)

![nav2](https://user-images.githubusercontent.com/91633223/203415103-e29d6ae4-f009-4936-bbb5-d5def4f9c4cd.png)

**Step 1**: Add a ‘Tabs’ component to the form and customize the tabs based on your requirements. Go to the API tabs and change the name of your tab component to ```tabs``` 
If you want name it something else, you can, but in steps 4 and 5 you will need to update the code to reflect what you named your tab group component.  e.g. if I name my tab group ```applicationSteps``` then the code for the next button would be 
```
const tab = form.getComponent('applicationSteps');
const index = tab.currentTab;
tab.setTab((index+1));
window.scrollTo(0,0);
```

![nav3](https://user-images.githubusercontent.com/91633223/203415241-980110ae-4be5-4e5d-946a-93e15d1e84d5.png)

**Step 2**: Add two ‘Button’ components that will switch the tabs back and forth. In this case, they are named ‘Previous’ and ‘Next’

**Step 3**: Click on the Settings (gear) icon for each button, and select the ‘Custom’ option from the ‘Action’ dropdown in the ‘Display' tab.

![nav4](https://user-images.githubusercontent.com/91633223/203415419-572e347d-10c4-4512-bdaa-6e3a1d442092.png)

**Step 4**: Add the following code in the ‘Button Custom Logic’ field

```
const tab = form.getComponent('tabs');
const index = tab.currentTab;
tab.setTab((index-1));
window.scrollTo(0,0);
```

![nav5](https://user-images.githubusercontent.com/91633223/203415546-b9e5223f-7c3e-44ef-a857-19fffc4baef0.png)

**Step 5**: Similarly, add the following code to the ‘Button Custom Logic’ section for the ‘Next’ button

```
const tab = form.getComponent('tabs');
const index = tab.currentTab;
tab.setTab((index+1));
window.scrollTo(0,0);
```

Save your changes and the buttons are now programmed to switch the tabs within the form. 

If the buttons aren't working yet, then you probably have a different value for the name of your tab group.
You can either change the code to match what you have named your tab group, or you can change you tab group name to match the code 
```tabs```

**[Back to top](#top)**