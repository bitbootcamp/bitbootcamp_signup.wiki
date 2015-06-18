Welcome to the bitbootcamp_signup wiki!
# Application Form
1. Generate the from from Wufoo and download the html/css from wufoo
2. Get the form from salesforce via its web-to-lead functionality
3. Modify the name of all the fields in the wufoo html/css code to match the fields name with salesforce form 
4. Modify the form action of wufoo html/css to match the action from salesforce form
```html
<form action="https://www.salesforce.com/servlet/servlet.WebToLead?encoding=UTF-8" method="POST">
```

5. Add the following two line in the wufoo html/css inside the form
```html
<input type=hidden name="oid" value="00D1a000000aDC9">
<input type=hidden name="retURL" value="http://www.bitbootcamp.com">
```
