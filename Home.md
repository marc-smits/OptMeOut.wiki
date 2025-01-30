# Project
This project aims to implement a webpage that allows natural persons residing in the European Union to send a letter to their GP (or other healthcare provider) stating they wish to opt-out of the European Health Data Space. 

There are two 'opt-outs':
1. primary use (for healthcare purposes, availability depends on national legislation) 
2. secondary use (other purposes, always available)

## Privacy
The website is developed 'zero-knowledge'. We do not store any information on the people using it (except for optional newsletter).

# Development
## Stucture & nav
- Home (the form)
- About (splash screen)
- Privacy page (splash screen)
- Language switch

## Form
The form will be generated based on JSON Schemas that represent the forms. Using [JSON Editor](https://github.com/json-editor/json-editor#json-editor) we have a flexible form builder that allows us to build different forms for different needs based on different countries.

A list of possible recipients is provided per country. All the possible opt outs will be supported for all countries. A basic template with all the form steps will be provided. Any step can be overridden in a countries form schema.

## Content & translations
Content needs to be translated without having do develop & maintain tools. Options:
- plain JSON 
- Markdown (easier)
- Use https://weblate.org/

## Payments
Payment provider may be different in each member state.

The account should be in the name of the natural person opting out, so we can use the data from the payment as identifying attributes in the letter send to the recipient, so letter needs to be generated after the payment was done. 

## Letter
The letter will consist of the following
- Addressee / Date / Subject
- body text
    + introduction
    + OptOut primary use (optional)
    + OptOut secondary use
    + closing remarks
- the natural person's details:
    + First name 
    + last name
    + date of birth
    + City of resicence
    + 4 digit's of identifying social security number (or other)

## Post
The letter will be sent by a third-party. User can choose to pay, a minimum of 0.01 euro is required. After finishing the form to send the letter, users can choose to subscribe to the newsletter.

Post delivery services:
- https://www.postbode.nu/
- https://www.pingen.nl
- https://www.impress.nl/diensten/online-brieven-versturen/
- https://sbpost.nl/print-to-send
- https://hybridmail.multipost.nl/

The idea is to create a statically generated set of webpages dependent on the locality of the user. We want to have all the data necessary for filling in the form on the client side. A way to generate the page could be with Hugo or a comparable generator. The different parts of the application will be outlined in more detail below.

[Laposta](https://laposta.nl/) will be used for newsletter subscription

## Deployment and hosting
We use Github Actions to deploy the code to the hosting party [Greenhost](https://greenhost.nl/). 
