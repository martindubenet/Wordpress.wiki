# Third party plugins

1. [Contact Form 7 – Conditional Fields](https://wordpress.org/plugins/cf7-conditional-fields/) : Allow a customized form that expands based on user’s inputs.
1. [Contact Form 7 Extension For Mailchimp](https://wordpress.org/plugins/contact-form-7-mailchimp-extension/)

# Enhance usability

Those lines of CSS will optimize the UX and responsiveness of any form generated via this plugin:

```
/*
 * CF7 alignment issues.
 */
.wpcf7-form span input:not([type="checkbox"]),
.wpcf7-form span textarea {
    margin-top: .3rem;
}
.wpcf7-form span.wpcf7-form-control.wpcf7-radio input {
    margin-top: 0;
}
.wpcf7-form span.wpcf7-form-control-wrap .wpcf7-radio {
    display: block;
    padding-top: .3rem;
}
.wpcf7-form .wpcf7-form-control.wpcf7-radio,
.wpcf7-form .wpcf7-form-control.wpcf7-checkbox .wpcf7-list-item {
    padding-top: .3rem;
}
/*
 * CF7 focused control stands out from the others for better UX.
 */
.wpcf7-captchar:focus,
.wpcf7-form .wpcf7-date:focus,
.wpcf7-form .wpcf7-number:focus,
.wpcf7-form .wpcf7-quiz:focus,
.wpcf7-form .wpcf7-select:focus,
.wpcf7-form .wpcf7-text:focus,
.wpcf7-form textarea:focus {
    border-color: #707070 !important;
}
```
