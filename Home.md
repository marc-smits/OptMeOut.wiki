Welcome to the OptMeOut wiki!

The idea is to create a statically generated set of webpages dependent on the locality of the user. We want to have all the data necessary for filling in the form on the client side. A way to generate the page could be with Hugo or a comparable generator.

The form will be generated using JSON (either JSON schema or JSON FORMS) and dependent in steps of the locality of the user.

A list of possible recipients is provided per country. All the possible opt outs will be supported for all countries.

The basic structure will be:

[country_name].json: 
* Form steps
  * For each step:
    * Form fields and their respective values.