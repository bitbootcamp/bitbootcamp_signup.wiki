Welcome to the bitbootcamp_signup wiki!
# Application Form
#####1. Generate the from from Wufoo and download the html/css from wufoo
#####2. Get the form from salesforce via its web-to-lead functionality
#####3. Modify the name of all the fields in the index.html code to match the fields name with salesforce form 
#####4. Modify the form action of index.html to match the action from salesforce form

```html
<form action="https://www.salesforce.com/servlet/servlet.WebToLead?encoding=UTF-8" method="POST">
```

#####5. Add the following two line in the wufoo html/css inside the form
```html
<input type=hidden name="oid" value="00D1a000000aDC9">
<input type=hidden name="retURL" value="http://www.bitbootcamp.com">
```
#####6. Put all the code in the css into the index.html
```html
<style>
    <!-- code from all css files -->
</style>
```
#####7. Get and modify the link of the raw code of index.html

https://**raw.githubusercontent.com**/bitbootcamp/bitbootcamp_signup/master/index.html

Change it to:

https://**rawgit.com**/bitbootcamp/bitbootcamp_signup/master/index.html

#####8. Put the link to wix or where you want to use
