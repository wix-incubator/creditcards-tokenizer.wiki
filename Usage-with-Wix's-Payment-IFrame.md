## Displaying the Form

Opening the following URL will display the credit cards form: https://pay.wix.com/cards/form?params={encodedParams}

Where `encodedParams` is a Base64 encoded stringified JSON object that includes the following fields:

* **fields** [array of strings] - List of required **payment method fields** (see below)
* **networks** [array of strings] - List of **supported networks** (see below)
* **locale** [string] - Locale in Java locale format (e.g., "en_US")
* **theme** [string] - Color theme (possible values: *dark*, *light*)
* **isMobile** [boolean] - If set to true will display a mobile friendly UI
* **focusOnMount** [boolean] - If the to true will set focus on the first input field once the form is mounted
* **spinnerRadius** [number] - Radius of loading spinner

### Payment Method Fields

Specifing one (or more) of the following fields in the **fields** param will render the appropriate input field in the credit card form:

* holderId
* holderName
* billingAddress
* billingPostalCode
* csc

### Supported Networks

By specifying one (or more) of the following networkds in the **networks** param, the form will approve cards whose number follows the network's vard schema (and display the network's icon in the supported cards list, above the form):

* visa
* mastercard
* amex
* discover
* diners
* dankort
* isracard
* jcb
* maestro
* unionpay

### Example

Opening the following URL:

https://pay.wix.com/cards/form?params=eyJmaWVsZHMiOlsiY3NjIiwiaG9sZGVyTmFtZSIsImJpbGxpbmdBZGRyZXNzIiwiYmlsbGluZ1Bvc3RhbENvZGUiXSwibmV0d29ya3MiOlsiZGlzY292ZXIiLCJhbWV4IiwiZGluZXJzIiwidmlzYSIsImpjYiIsIm1hc3RlcmNhcmQiLCJ1bmlvbnBheSIsIm1hZXN0cm8iXSwibG9jYWxlIjoiZW5fVVMiLCJ0aGVtZSI6ImxpZ2h0Iiwic3Bpbm5lclJhZGl1cyI6MzB9

Which is created by the following code:

```js
`https://pay.wix.com/cards/form?params=${window.btoa(JSON.stringify({
    "fields": ["csc", "holderName", "billingAddress", "billingPostalCode"],
    "networks": ["discover", "amex", "diners", "visa", "jcb", "mastercard", "unionpay", "maestro"],
    "locale": "en_US",
    "theme": "light",
    "spinnerRadius": 30
}))}`
```

Will display this form:

![Credit card form](http://i.imgur.com/J2yRXjB.png)

## Listening to Events

The form communicates with the containing page using window.postMessage.

Each message contains a `type` and `data` fields.

Messages are differentiated by their `type`. The `data` contains additional data (such as card token, required iframe height, etc...).

### Events

**submit**

Fired after the user clicks the Submit button, the form approves the entered details and generates a token. That token, along with the users details is sent in the event's `data` object, see example below

**resize**

Fired after the component is mounted and computes its required height (useful when you want to display the form in its entirety, losing the scrollbar). See example below to learn how to extract the required height.

**close**

Altough the form does not display a "Cancel" button, we will sometimes want to allow the users to close the form by clicking the Esc button (while the form holds the window's focus). The "close" event is fired when this happens.

Note that nothing else happens (the forms doesn't unmount itself, the fields won't become disabled, etc...). This event is only here to let the containing window know that the user clicked Esc.

### Example

```js
window.addEventListener('message', onWindowMessage);

function onWindowMessage(e) {
    let event = e.data;

    if (event.type === 'submit') {
        console.log(event.data);
        // Will print:
        // {
        //   "token": {
        //     "token": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
        //     "creditCard": {
        //       "lastDigits": "1234",
        //       "expiration": {
        //         "year": 2020,
        //         "month": 1
        //       },
        //       "network": "visa",
        //       "additionalFields": {
        //         "holderId": null,
        //         "holderName": "Bob Putnamesky",
        //         "billingAddress": "Beverly Hills",
        //         "billingPostalCode": "90210",
        //         "billingAddressDetailed": null
        //       }
        //     }
        //   }
        // }
    } else if (event.type === 'resize') {
        console.log(event.data);
        // Will print:
        // {
        //   "height": 400
        // }
    } else if (event.type === 'close') {
        console.log('close me!');
    }
}
```

**Note:** For Internet Explorer 10 you should use [attachEvent](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/attachEvent).