# Welcome to the OptMeOut wiki!

This project aims to implement a webpage that allows natural persons residing in the European Union to send a letter to their GP or other healthcare provider stating they wish to opt out of the primary, secondary or both (more info needed here). This letter will be sent by a third-party. User can choose to pay, a minimum of 0.01 euro is required. After finishing the form to send the letter, users can choose to subscribe to the newsletter.

The idea is to create a statically generated set of webpages dependent on the locality of the user. We want to have all the data necessary for filling in the form on the client side. A way to generate the page could be with Hugo or a comparable generator. The different parts of the application will be outlined in more detail below.

## Form

The form will be generated based on JSON Schemas that represent the forms. Using [JSON Editor](https://github.com/json-editor/json-editor#json-editor) we have a flexible form builder that allows us to build different forms for different needs based on different countries.

A list of possible recipients is provided per country. All the possible opt outs will be supported for all countries. A basic template with all the form steps will be provided. Any step can be overridden in a countries form schema.