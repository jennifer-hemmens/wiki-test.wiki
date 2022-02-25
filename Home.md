---
generator: DocBook XSL Stylesheets V1.79.1
title: Mollie Payments for Gambio
viewport: width=device-width, initial-scale=1.0
---

::: navheader
  Mollie Payments for [Gambio]{.phrase}                                                              
  ------------------------------------------------------------------------ ------------------------- ------------------------------------------------------------------------------------------------------------------
  [Prev](UUID-7fa2133f-02f5-972d-b62b-b48760dee876.html){accesskey="p"}     Gambio EN documentation     [Next](UUID-2e646b2b-15bc-ee76-05c7-3d90a790aa6d.html#UUID-761c8e5a-ca87-60a5-d16e-a4474cb9de3f){accesskey="n"}

------------------------------------------------------------------------
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
## []{#UUID-2e646b2b-15bc-ee76-05c7-3d90a790aa6d}Mollie Payments for [Gambio]{.phrase} {#mollie-payments-for-gambio .title style="clear: both"}
:::

</div>
:::

::: {.section .normal .normal lang="en" dir="ltr"}
::: titlepage
<div>

::: title
### []{#UUID-761c8e5a-ca87-60a5-d16e-a4474cb9de3f}About Mollie payments {#about-mollie-payments .title}
:::

<div>

::: abstract
**Abstract**

Mollie offers you quick and easy access to [20+]{.phrase}
[[](https://www.mollie.com/en/payments){.link
target="_blank"}[]{#UUID-761c8e5a-ca87-60a5-d16e-a4474cb9de3f_url_mollie_payment_methods}payment
methods]{#UUID-761c8e5a-ca87-60a5-d16e-a4474cb9de3f_url_mollie_payment_methods}
including [Apple Pay]{.phrase}, [credit cards]{.phrase},
[PayPal]{.phrase}, and [Klarna Pay Later]{.phrase}.
:::

</div>

</div>
:::

Install the Mollie Payments for [Gambio]{.phrase} [module]{.phrase}, and
start accepting online payments with all major payment methods within
minutes. Mollie supports both domestic and international payments,
maximising security, and reducing your administrative load.

At Mollie you only pay for successful transactions. There are no minimum
or hidden costs, and you can opt out of the contract at any time, free
of obligation. Read more about our pricing model on
[[](https://www.mollie.com/en/pricing/){.link
target="_blank"}[]{#UUID-761c8e5a-ca87-60a5-d16e-a4474cb9de3f_url_mollie_pricing_page}Mollie
pricing]{#UUID-761c8e5a-ca87-60a5-d16e-a4474cb9de3f_url_mollie_pricing_page}.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
### []{#UUID-44367127-53ee-a7d5-1114-8d4fb106e61f}Create a Mollie account {#create-a-mollie-account .title}
:::

<div>

::: abstract
**Abstract**

Create a Mollie account to generate the API keys that you need to
connect your [Gambio]{.phrase} [shop]{.phrase} with Mollie payment
methods.
:::

</div>

</div>
:::

To create a Mollie account, you need the following:

::: itemizedlist
-   Your Chamber of Commerce details

-   Your
    [stakeholder](https://help.mollie.com/hc/en-us/articles/4405750362642){.link
    target="_blank"} details

-   Your website details

-   Your bank account details

-   A photo or scan of your passport, identity card, or residence permit
:::

To process payments through Mollie, you need a Mollie account to
retrieve the API keys used to authorise your [Gambio]{.phrase}
[shop]{.phrase}. Your Mollie account also enables you to manage
transactions as a backup to [Gambio]{.phrase}.

To create a Mollie account, follow the steps below.

::: procedure
1.  Gather the information listed in ???.

2.  Follow the procedure described in the [Mollie Knowledge
    Base]{.phrase} article [How do I create an
    account?](https://help.mollie.com/hc/en-us/articles/210709969-How-do-I-create-an-account-){.link
    target="_blank"}
:::

You have created a Mollie account, and now have access to the API keys
you need to connect Mollie to your [Gambio]{.phrase} [shop]{.phrase}.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
### []{#UUID-5c11cf00-fefc-e16a-de69-9bd801d7daf1}Install Mollie {#install-mollie .title}
:::

<div>

::: abstract
**Abstract**

Install Mollie to access to [20+]{.phrase} popular payment methods that
you can offer to customers in your [Gambio]{.phrase} [shop]{.phrase}.
:::

</div>

</div>
:::

::: itemizedlist
-   Create a Mollie account

-   Find out which [Gambio]{.phrase} version you\'re using so that you
    can download the correct Mollie [module]{.phrase}.

-   Install an FTP client such as Filezilla, Free FTP, Cyberduck, or
    WinSCP.
:::

To install Mollie Payments for [Gambio]{.phrase}, follow the steps
below.

::: procedure
1.  Go to [[](https://github.com/mollie/gambio/releases){.link
    target="_blank"}[]{#UUID-5c11cf00-fefc-e16a-de69-9bd801d7daf1_url_mollie_release_page}Mollie-Gambio
    releases]{#UUID-5c11cf00-fefc-e16a-de69-9bd801d7daf1_url_mollie_release_page}.

2.  Find your Gambio version.

3.  Download the Mollie file under
    [[]{#UUID-5c11cf00-fefc-e16a-de69-9bd801d7daf1_title_assets}
    [Assets]{.guilabel} ]{.phrase}.

4.  Extract the contents of the downloaded file and copy them to the
    root directory of your [Gambio]{.phrase} [shop]{.phrase} web server
    , using your FTP client.

5.  Go to
    [[]{#UUID-5c11cf00-fefc-e16a-de69-9bd801d7daf1_ui_breadcrumb_toolkit_cache}
    [Toolkit]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Cache in your [Gambio]{.phrase} [dashboard]{.phrase} and clear
    the following caches:

    ::: itemizedlist
    -   module

    -   output

    -   text
    :::

6.  Go to
    [[]{#UUID-5c11cf00-fefc-e16a-de69-9bd801d7daf1_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center in your [Gambio]{.phrase} [dashboard]{.phrase}.

7.  Select [Mollie]{.guilabel} from the list.

8.  Click
    [[]{#UUID-5c11cf00-fefc-e16a-de69-9bd801d7daf1_ui_button_install}
    [Install]{.guilabel} ]{.phrase}.
:::

You have installed the Mollie plugin in your [Gambio]{.phrase}
[shop]{.phrase}.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
### []{#UUID-f41ad5d2-7891-8d16-c409-b6246b5fa538}Set up API keys {#set-up-api-keys .title}
:::

<div>

::: abstract
**Abstract**

Set up the API keys needed to authorise your [Gambio]{.phrase}
[shop]{.phrase} to process payments through Mollie.
:::

</div>

</div>
:::

::: itemizedlist
-   [[](https://www.mollie.com/dashboard/signup){.link
    target="_blank"}[]{#UUID-f41ad5d2-7891-8d16-c409-b6246b5fa538_url_mollie_signup_page}Create
    a Mollie
    account]{#UUID-f41ad5d2-7891-8d16-c409-b6246b5fa538_url_mollie_signup_page}

-   Install the Mollie [module]{.phrase}
:::

Mollie provides you with a set of [API
keys](https://help.mollie.com/hc/en-us/articles/360023732273-What-is-an-API-key-){.link
target="_blank"}, which it uses to identify and authenticate payment
requests coming from your [Gambio]{.phrase} [shop]{.phrase}.

::: itemizedlist
-   [**Test API key**]{.bold .bold}: This key is available after setting
    up your Mollie account. Use it to simulate payment transactions that
    test your chosen payment methods and payment statuses.

-   [**Live API key**]{.bold .bold}: This key is available after Mollie
    has approved your account and is used to process real transactions.
:::

To set up your API keys, follow the steps below.

::: procedure
1.  Log in to your
    [[](https://www.mollie.com/dashboard/login?lang=en){.link
    target="_blank"}[]{#UUID-f41ad5d2-7891-8d16-c409-b6246b5fa538_url_mollie_signin_page}Mollie
    dashboard]{#UUID-f41ad5d2-7891-8d16-c409-b6246b5fa538_url_mollie_signin_page}.

2.  Go to
    [[]{#UUID-f41ad5d2-7891-8d16-c409-b6246b5fa538_ui_breadcrumb_api_keys}
    [Developers \> API keys]{.guilabel} ]{.phrase}.

3.  Copy the API keys you see there.

4.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-f41ad5d2-7891-8d16-c409-b6246b5fa538_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

5.  Select Mollie from the module list and click
    [[]{#UUID-f41ad5d2-7891-8d16-c409-b6246b5fa538_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

6.  Paste the API keys into their respective fields.

7.  [Enable or disable test mode as
    appropriate.](UUID-2e646b2b-15bc-ee76-05c7-3d90a790aa6d.html#UUID-c12982f1-e33c-c61d-cec0-8fe30d16f474 "View Mollie notifications"){.link}

8.  Click
    [[]{#UUID-f41ad5d2-7891-8d16-c409-b6246b5fa538_ui_button_verify_token}
    [Verify token]{.guilabel} ]{.phrase} to confirm that your API keys
    work.

9.  Click
    [[]{#UUID-f41ad5d2-7891-8d16-c409-b6246b5fa538_ui_button_save_changes}Save
    changes]{.phrase}.
:::

Your are now connected with Mollie and can use Mollie payment methods in
your [Gambio]{.phrase} [shop]{.phrase}.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
### []{#UUID-8de89daf-736d-2950-a8e4-66620c93c696}Configure Mollie {#configure-mollie .title}
:::

</div>
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
#### []{#UUID-c723f76c-5fed-1d00-2da9-cf508ccd9438}Enable Mollie payment methods {#enable-mollie-payment-methods .title}
:::

</div>
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
##### []{#UUID-3b2876c3-996e-8b84-135d-820851a4b317}Introduction {#introduction .title}
:::

<div>

::: abstract
**Abstract**

You can apply the default payment method settings or configure them,
depending on your needs.
:::

</div>

</div>
:::
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
##### []{#UUID-3dfb78ac-e227-5f91-62c1-a1e6db7b4fdf}Enable Apple Pay {#enable-apple-pay .title}
:::

</div>
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-866785a8-1518-e3d8-2e89-8207cd17125c}About [Apple Pay]{.phrase} {#about-apple-pay .title}
:::

<div>

::: abstract
**Abstract**

[Apple Pay]{.phrase} enables your customers to make online purchases in
Safari and Apple devices without having to create an account, enter card
details, or fill out lengthy forms.
:::

</div>

</div>
:::

All your customer needs to use [Apple Pay]{.phrase} with Mollie is a
credit card, an [Apple
ID](https://support.apple.com/en-us/HT211687){.link target="_blank"},
and the Safari web browser. After selecting [Apple Pay]{.phrase}, they
verify their identity with their Touch or Face ID, or Apple ID. Your
customer\'s credit card details are stored in their Apple account.
[Apple Pay]{.phrase} takes care of the rest. Read more on
[[](https://www.mollie.com/en/payments/apple-pay){.link
target="_blank"}[]{#UUID-866785a8-1518-e3d8-2e89-8207cd17125c_url_mollie_apple_pay_page}Mollie
Apple
Pay]{#UUID-866785a8-1518-e3d8-2e89-8207cd17125c_url_mollie_apple_pay_page}.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-1e1bb91a-7892-5103-194a-3fb424a7dba3}Add [Apple Pay]{.phrase} to your checkout {#add-apple-pay-to-your-checkout .title}
:::

<div>

::: abstract
**Abstract**

Add [Apple Pay]{.phrase} in your [Gambio]{.phrase} [shop]{.phrase} to
offer it in your checkout.
:::

</div>

</div>
:::

Enable [Apple Pay]{.phrase} in your Mollie Dashboard under
[[]{#UUID-1e1bb91a-7892-5103-194a-3fb424a7dba3_ui_breadcrumb_payment_methods}
[Settings \> Website profiles \> Payment methods]{.guilabel} ]{.phrase}.

To install [Apple Pay]{.phrase} in your [Gambio]{.phrase}
[shop]{.phrase}, follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-1e1bb91a-7892-5103-194a-3fb424a7dba3_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-1e1bb91a-7892-5103-194a-3fb424a7dba3_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to [Apple Pay]{.phrase}.

    If you see
    [[]{#UUID-1e1bb91a-7892-5103-194a-3fb424a7dba3_ui_status_payment_method}
    [Disabled]{.guilabel} ]{.phrase} in the
    [[]{#UUID-1e1bb91a-7892-5103-194a-3fb424a7dba3_ui_column_name_mollie_payment_method_status}
    [Mollie status]{.guilabel} ]{.phrase} column, enable [Apple
    Pay]{.phrase} in your Mollie Dashboard before you continue.

4.  Click
    [[]{#UUID-1e1bb91a-7892-5103-194a-3fb424a7dba3_ui_button_install}
    [Install]{.guilabel} ]{.phrase}.
:::

[Apple Pay]{.phrase} is now installed in your [Gambio]{.phrase}
[shop]{.phrase}ddd with the default settings, and your customers can
select it as their payment method.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-6e90e2a7-1400-249a-a519-67f1721e7611}Change [Apple Pay]{.phrase} display and behaviour {#change-apple-pay-display-and-behaviour .title}
:::

<div>

::: abstract
**Abstract**

Customise how [Apple Pay]{.phrase} looks and behaves in your
[Gambio]{.phrase} [shop]{.phrase}.
:::

</div>

</div>
:::

To configure [Apple Pay]{.phrase} settings for your [Gambio]{.phrase}
[shop]{.phrase}, follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-6e90e2a7-1400-249a-a519-67f1721e7611_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-6e90e2a7-1400-249a-a519-67f1721e7611_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to [Apple Pay]{.phrase} and click
    [[]{#UUID-6e90e2a7-1400-249a-a519-67f1721e7611_ui_button_configure}
    [Configure]{.guilabel} ]{.phrase}.

4.  Click [[]{#UUID-6e90e2a7-1400-249a-a519-67f1721e7611_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase} and configure your settings.

    ::: {.table .table-responsive}
    []{#idm46019175792432}
    **Table 1. Apple Pay settings**

    ::: {.table .table-responsive-contents}
    +-----------------+-----------------+-----------------------------------+
    | Setting         | Default value   | Description                       |
    +=================+=================+===================================+
    | [[]{#UUID-      | Default logo    | Upload the image to be displayed  |
    | 6e90e2a7-1400-2 | imported from   | as the payment method logo on     |
    | 49a-a519-67f172 | Mollie          | your checkout page.               |
    | 1e7611_fn_payme |                 |                                   |
    | nt_method_logo} |                 |                                   |
    | [L              |                 |                                   |
    | ogo]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-6e    | ---             | Specify the payment method name   |
    | 90e2a7-1400-249 |                 | to be displayed on your checkout  |
    | a-a519-67f1721e |                 | page.                             |
    | 7611_fn_checkou |                 |                                   |
    | t_display_name} |                 |                                   |
    | [Checkout       |                 |                                   |
    | n               |                 |                                   |
    | ame]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-6     | ---             | Specify additional information to |
    | e90e2a7-1400-24 |                 | be displayed for the payment      |
    | 9a-a519-67f1721 |                 | method on your checkout page.     |
    | e7611_fn_checko |                 |                                   |
    | ut_description} |                 |                                   |
    | [Checkout       |                 |                                   |
    | descript        |                 |                                   |
    | ion]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-6e9   | Payments API    | Specify the Mollie API to be used |
    | 0e2a7-1400-249a |                 | for handling transactions in your |
    | -a519-67f1721e7 |                 | web shop:                         |
    | 611_fn_transact |                 |                                   |
    | ion_api_method} |                 | ::: itemizedlist                  |
    | [API            |                 | -   [[]                           |
    | met             |                 | (https://docs.mollie.com/referenc |
    | hod]{.guilabel} |                 | e/v2/payments-api/overview){.link |
    | ]{.phrase}      |                 |     target="_blank"}[]{#UUID-     |
    |                 |                 | 6e90e2a7-1400-249a-a519-67f1721e7 |
    |                 |                 | 611_url_dev_payments_api}Payments |
    |                 |                 |     API                           |
    |                 |                 | ]{#UUID-6e90e2a7-1400-249a-a519-6 |
    |                 |                 | 7f1721e7611_url_dev_payments_api} |
    |                 |                 |                                   |
    |                 |                 | -   [                             |
    |                 |                 | [](https://docs.mollie.com/refere |
    |                 |                 | nce/v2/orders-api/overview){.link |
    |                 |                 |     target="_blank"}[]{#          |
    |                 |                 | UUID-6e90e2a7-1400-249a-a519-67f1 |
    |                 |                 | 721e7611_url_dev_order_api}Orders |
    |                 |                 |                                   |
    |                 |                 | API]{#UUID-6e90e2a7-1400-249a-a51 |
    |                 |                 | 9-67f1721e7611_url_dev_order_api} |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                Klarna payment met |
    |                 |                 | hods only support the Orders API. |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | All countries   | Select the countries to be        |
    | 6e90e2a7-1400-2 | supported       | supported by the                  |
    | 49a-a519-67f172 |                 | [[]{#UU                           |
    | 1e7611_fn_suppo |                 | ID-6e90e2a7-1400-249a-a519-67f172 |
    | rted_countries} |                 | 1e7611_fn_transaction_api_method} |
    | [Allow payment  |                 | [API method]{.guilabel}           |
    | to specific     |                 | ]{.phrase}.                       |
    | countr          |                 |                                   |
    | ies]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | 28              | Specify the length of the order   |
    | 6e90e2a7-1400-2 |                 | expiry period.                    |
    | 49a-a519-67f172 |                 |                                   |
    | 1e7611_fn_order |                 | ::: {.note style="margin-le       |
    | _expiry_period} |                 | ft: 0.5in; margin-right: 0.5in;"} |
    | [Days to        |                 |                                   |
    | exp             |                 |  -------------------------------- |
    | ire]{.guilabel} |                 | ---- ---------------------------- |
    | ]{.phrase}      |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |        This setting is only avail |
    |                 |                 | able when you use the Orders API. |
    |                 |                 |                                   |
    |                 |                 |  -------------------------------- |
    |                 |                 | ---- ---------------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | ---             | Specify the value to be displayed |
    | 6e90e2a7-1400-2 |                 | in the payment details            |
    | 49a-a519-67f172 |                 | description of a transaction      |
    | 1e7611_fn_trans |                 | listed on the                     |
    | action_id_type} |                 | [[]{                              |
    | [Transaction    |                 | #UUID-6e90e2a7-1400-249a-a519-67f |
    | descript        |                 | 1721e7611_ui_breadcrumb_payments} |
    | ion]{.guilabel} |                 | [Transactions \>                  |
    | ]{.phrase}      |                 | Payments]{.guilabel} ]{.phrase}   |
    |                 |                 | page of your Mollie dashboard.    |
    |                 |                 | The following variables are       |
    |                 |                 | available:                        |
    |                 |                 |                                   |
    |                 |                 | ::: itemizedlist                  |
    |                 |                 | -   {orderNumber}                 |
    |                 |                 |                                   |
    |                 |                 | -   {storeName}                   |
    |                 |                 |                                   |
    |                 |                 | -   {customerFirstname}           |
    |                 |                 |                                   |
    |                 |                 | -   {customerLastname}            |
    |                 |                 |                                   |
    |                 |                 | -   {customerCompany}             |
    |                 |                 |                                   |
    |                 |                 | -   {cartNumber}.                 |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                                   |
    |                 |                 |      This setting is only availab |
    |                 |                 | le when you use the Payments API. |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-6     | ---             | Specify an alias that will be     |
    | e90e2a7-1400-24 |                 | shown in the                      |
    | 9a-a519-67f1721 |                 | [[]{                              |
    | e7611_fn_order_ |                 | #UUID-6e90e2a7-1400-249a-a519-67f |
    | overview_alias} |                 | 1721e7611_ui_column_name_product} |
    | [Alias for      |                 | [Product]{.guilabel} ]{.phrase}   |
    | orders          |                 | column the                        |
    | overv           |                 | [[]{#                             |
    | iew]{.guilabel} |                 | UUID-6e90e2a7-1400-249a-a519-67f1 |
    | ]{.phrase}      |                 | 721e7611_ui_page_orders_overview} |
    |                 |                 | [Orders]{.guilabel} ]{.phrase}    |
    |                 |                 | overview page of your             |
    |                 |                 | [Gambio]{.phrase}                 |
    |                 |                 | [dashboard]{.phrase}.             |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-6e90e | 0               | Specify an additional charge for  |
    | 2a7-1400-249a-a |                 | a payment transaction in the      |
    | 519-67f1721e761 |                 | default currency. If this field   |
    | 1_fn_payment_me |                 | is left empty, no surcharge will  |
    | thod_surcharge} |                 | be added.                         |
    | [Surcha         |                 |                                   |
    | rge]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID       | 0               | Specify the order in which        |
    | -6e90e2a7-1400- |                 | payment methods are displayed in  |
    | 249a-a519-67f17 |                 | your checkout.                    |
    | 21e7611_fn_disp |                 |                                   |
    | lay_sort_order} |                 | ::: itemizedlist                  |
    | [Sort order of  |                 | -   The default sort order is the |
    | display in      |                 |     order in which payment        |
    | check           |                 |     methods are displayed in your |
    | out]{.guilabel} |                 |     Mollie dashboard.             |
    | ]{.phrase}      |                 |                                   |
    |                 |                 | -   The lowest value is displayed |
    |                 |                 |     first on your checkout page.  |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]             | On              | Specify whether the payment       |
    | {#UUID-6e90e2a7 |                 | method should be displayed in     |
    | -1400-249a-a519 |                 | your checkout.                    |
    | -67f1721e7611_f |                 |                                   |
    | n_enable_paymen |                 |                                   |
    | t_method}Enable |                 |                                   |
    | payment         |                 |                                   |
    | met             |                 |                                   |
    | hod]{.guilabel} |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    :::
    :::

    \

5.  Click
    [[]{#UUID-6e90e2a7-1400-249a-a519-67f1721e7611_ui_button_save_settings}
    [Update]{.guilabel} ]{.phrase} to save your settings.
:::

You now offer Mollie [Apple Pay]{.phrase} as a payment method on the
[checkout page]{.phrase} of your [Gambio]{.phrase} [shop]{.phrase}
customised to look and behave the way you want.
:::
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
##### []{#UUID-01a4b172-e7c9-8a2b-9c1c-08f9486a78d9}Enable Bancontact {#enable-bancontact .title}
:::

</div>
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-dea3e78f-7930-d770-fea3-1258f5104af0}About [Bancontact]{.phrase} {#about-bancontact .title}
:::

<div>

::: abstract
**Abstract**

[Bancontact]{.phrase} is the most used payment method in Belgium. With
Mollie you only pay a set, low fee for every successful transaction.
:::

</div>

</div>
:::

Payments made with [Bancontact]{.phrase} are guaranteed and immediately
confirmed. This means that payments are final and can\'t be cancelled by
customers. What\'s more, [Bancontact]{.phrase} payments are protected
using 3D-secure technology. [Bancontact]{.phrase} also offers an app,
which makes paying online even easier. Read more on the
[[](https://www.mollie.com/en/payments/bancontact){.link
target="_blank"}[]{#UUID-dea3e78f-7930-d770-fea3-1258f5104af0_url_mollie_bancontact_page}Mollie
Bancontact]{#UUID-dea3e78f-7930-d770-fea3-1258f5104af0_url_mollie_bancontact_page}.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-c414140d-721c-7c86-6707-aa038939ece7}Install[Bancontact]{.phrase} {#installbancontact .title}
:::

<div>

::: abstract
**Abstract**

Install [Bancontact]{.phrase} in your [Gambio]{.phrase} [shop]{.phrase}
to offer it in your checkout.
:::

</div>

</div>
:::

Make sure you enable [Bancontact]{.phrase} in your Mollie Dashboard
under
[[]{#UUID-c414140d-721c-7c86-6707-aa038939ece7_ui_breadcrumb_payment_methods}
[Settings \> Website profiles \> Payment methods]{.guilabel} ]{.phrase}.

To install [Bancontact]{.phrase} in your [Gambio]{.phrase}
[shop]{.phrase}, follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-c414140d-721c-7c86-6707-aa038939ece7_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-c414140d-721c-7c86-6707-aa038939ece7_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to [Bancontact]{.phrase}.

    If you see
    [[]{#UUID-c414140d-721c-7c86-6707-aa038939ece7_ui_status_payment_method}
    [Disabled]{.guilabel} ]{.phrase} in the
    [[]{#UUID-c414140d-721c-7c86-6707-aa038939ece7_ui_column_name_mollie_payment_method_status}
    [Mollie status]{.guilabel} ]{.phrase} column, enable
    [Bancontact]{.phrase} in your Mollie Dashboard before you continue.

4.  Click
    [[]{#UUID-c414140d-721c-7c86-6707-aa038939ece7_ui_button_install}
    [Install]{.guilabel} ]{.phrase}.
:::

You have installed [Bancontact]{.phrase} in your [Gambio]{.phrase}
[shop]{.phrase}. It will be displayed as a payment method in your
checkout using default settings.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-6621b732-fade-10dc-2bb9-01002ec416a6}Configure[Bancontact]{.phrase} {#configurebancontact .title}
:::

<div>

::: abstract
**Abstract**

Control how [Bancontact]{.phrase} looks and behaves in your
[Gambio]{.phrase} [shop]{.phrase}.
:::

</div>

</div>
:::

To configure the settings of your Mollie [Bancontact]{.phrase} payment
method, follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-6621b732-fade-10dc-2bb9-01002ec416a6_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-6621b732-fade-10dc-2bb9-01002ec416a6_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to [Bancontact]{.phrase} and click
    [[]{#UUID-6621b732-fade-10dc-2bb9-01002ec416a6_ui_button_configure}
    [Configure]{.guilabel} ]{.phrase}.

4.  Click [[]{#UUID-6621b732-fade-10dc-2bb9-01002ec416a6_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase} and configure your settings.

    ::: {.table .table-responsive}
    []{#idm46019175676928}
    **Table 2. Apple Pay settings**

    ::: {.table .table-responsive-contents}
    +-----------------+-----------------+-----------------------------------+
    | Setting         | Default value   | Description                       |
    +=================+=================+===================================+
    | [[]{#UUID-      | Default logo    | Upload the image to be displayed  |
    | 6621b732-fade-1 | imported from   | as the payment method logo on     |
    | 0dc-2bb9-01002e | Mollie          | your checkout page.               |
    | c416a6_fn_payme |                 |                                   |
    | nt_method_logo} |                 |                                   |
    | [L              |                 |                                   |
    | ogo]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-66    | ---             | Specify the payment method name   |
    | 21b732-fade-10d |                 | to be displayed on your checkout  |
    | c-2bb9-01002ec4 |                 | page.                             |
    | 16a6_fn_checkou |                 |                                   |
    | t_display_name} |                 |                                   |
    | [Checkout       |                 |                                   |
    | n               |                 |                                   |
    | ame]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-6     | ---             | Specify additional information to |
    | 621b732-fade-10 |                 | be displayed for the payment      |
    | dc-2bb9-01002ec |                 | method on your checkout page.     |
    | 416a6_fn_checko |                 |                                   |
    | ut_description} |                 |                                   |
    | [Checkout       |                 |                                   |
    | descript        |                 |                                   |
    | ion]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-662   | Payments API    | Specify the Mollie API to be used |
    | 1b732-fade-10dc |                 | for handling transactions in your |
    | -2bb9-01002ec41 |                 | web shop:                         |
    | 6a6_fn_transact |                 |                                   |
    | ion_api_method} |                 | ::: itemizedlist                  |
    | [API            |                 | -   [[]                           |
    | met             |                 | (https://docs.mollie.com/referenc |
    | hod]{.guilabel} |                 | e/v2/payments-api/overview){.link |
    | ]{.phrase}      |                 |     target="_blank"}[]{#UUID-     |
    |                 |                 | 6621b732-fade-10dc-2bb9-01002ec41 |
    |                 |                 | 6a6_url_dev_payments_api}Payments |
    |                 |                 |     API                           |
    |                 |                 | ]{#UUID-6621b732-fade-10dc-2bb9-0 |
    |                 |                 | 1002ec416a6_url_dev_payments_api} |
    |                 |                 |                                   |
    |                 |                 | -   [                             |
    |                 |                 | [](https://docs.mollie.com/refere |
    |                 |                 | nce/v2/orders-api/overview){.link |
    |                 |                 |     target="_blank"}[]{#          |
    |                 |                 | UUID-6621b732-fade-10dc-2bb9-0100 |
    |                 |                 | 2ec416a6_url_dev_order_api}Orders |
    |                 |                 |                                   |
    |                 |                 | API]{#UUID-6621b732-fade-10dc-2bb |
    |                 |                 | 9-01002ec416a6_url_dev_order_api} |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                Klarna payment met |
    |                 |                 | hods only support the Orders API. |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | All countries   | Select the countries to be        |
    | 6621b732-fade-1 | supported       | supported by the                  |
    | 0dc-2bb9-01002e |                 | [[]{#UU                           |
    | c416a6_fn_suppo |                 | ID-6621b732-fade-10dc-2bb9-01002e |
    | rted_countries} |                 | c416a6_fn_transaction_api_method} |
    | [Allow payment  |                 | [API method]{.guilabel}           |
    | to specific     |                 | ]{.phrase}.                       |
    | countr          |                 |                                   |
    | ies]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | 28              | Specify the length of the order   |
    | 6621b732-fade-1 |                 | expiry period.                    |
    | 0dc-2bb9-01002e |                 |                                   |
    | c416a6_fn_order |                 | ::: {.note style="margin-le       |
    | _expiry_period} |                 | ft: 0.5in; margin-right: 0.5in;"} |
    | [Days to        |                 |                                   |
    | exp             |                 |  -------------------------------- |
    | ire]{.guilabel} |                 | ---- ---------------------------- |
    | ]{.phrase}      |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |        This setting is only avail |
    |                 |                 | able when you use the Orders API. |
    |                 |                 |                                   |
    |                 |                 |  -------------------------------- |
    |                 |                 | ---- ---------------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | ---             | Specify the value to be displayed |
    | 6621b732-fade-1 |                 | in the payment details            |
    | 0dc-2bb9-01002e |                 | description of a transaction      |
    | c416a6_fn_trans |                 | listed on the                     |
    | action_id_type} |                 | [[]{                              |
    | [Transaction    |                 | #UUID-6621b732-fade-10dc-2bb9-010 |
    | descript        |                 | 02ec416a6_ui_breadcrumb_payments} |
    | ion]{.guilabel} |                 | [Transactions \>                  |
    | ]{.phrase}      |                 | Payments]{.guilabel} ]{.phrase}   |
    |                 |                 | page of your Mollie dashboard.    |
    |                 |                 | The following variables are       |
    |                 |                 | available:                        |
    |                 |                 |                                   |
    |                 |                 | ::: itemizedlist                  |
    |                 |                 | -   {orderNumber}                 |
    |                 |                 |                                   |
    |                 |                 | -   {storeName}                   |
    |                 |                 |                                   |
    |                 |                 | -   {customerFirstname}           |
    |                 |                 |                                   |
    |                 |                 | -   {customerLastname}            |
    |                 |                 |                                   |
    |                 |                 | -   {customerCompany}             |
    |                 |                 |                                   |
    |                 |                 | -   {cartNumber}.                 |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                                   |
    |                 |                 |      This setting is only availab |
    |                 |                 | le when you use the Payments API. |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-6     | ---             | Specify an alias that will be     |
    | 621b732-fade-10 |                 | shown in the                      |
    | dc-2bb9-01002ec |                 | [[]{                              |
    | 416a6_fn_order_ |                 | #UUID-6621b732-fade-10dc-2bb9-010 |
    | overview_alias} |                 | 02ec416a6_ui_column_name_product} |
    | [Alias for      |                 | [Product]{.guilabel} ]{.phrase}   |
    | orders          |                 | column the                        |
    | overv           |                 | [[]{#                             |
    | iew]{.guilabel} |                 | UUID-6621b732-fade-10dc-2bb9-0100 |
    | ]{.phrase}      |                 | 2ec416a6_ui_page_orders_overview} |
    |                 |                 | [Orders]{.guilabel} ]{.phrase}    |
    |                 |                 | overview page of your             |
    |                 |                 | [Gambio]{.phrase}                 |
    |                 |                 | [dashboard]{.phrase}.             |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-6621b | 0               | Specify an additional charge for  |
    | 732-fade-10dc-2 |                 | a payment transaction in the      |
    | bb9-01002ec416a |                 | default currency. If this field   |
    | 6_fn_payment_me |                 | is left empty, no surcharge will  |
    | thod_surcharge} |                 | be added.                         |
    | [Surcha         |                 |                                   |
    | rge]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID       | 0               | Specify the order in which        |
    | -6621b732-fade- |                 | payment methods are displayed in  |
    | 10dc-2bb9-01002 |                 | your checkout.                    |
    | ec416a6_fn_disp |                 |                                   |
    | lay_sort_order} |                 | ::: itemizedlist                  |
    | [Sort order of  |                 | -   The default sort order is the |
    | display in      |                 |     order in which payment        |
    | check           |                 |     methods are displayed in your |
    | out]{.guilabel} |                 |     Mollie dashboard.             |
    | ]{.phrase}      |                 |                                   |
    |                 |                 | -   The lowest value is displayed |
    |                 |                 |     first on your checkout page.  |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    :::
    :::

    \

5.  If [Bancontact]{.phrase} isn\'t already activated, activate it using
    the
    [[]{#UUID-6621b732-fade-10dc-2bb9-01002ec416a6_ui_toggle_enable_payment_method}
    [Enable payment method]{.guilabel} ]{.phrase} toggle.

6.  Click
    [[]{#UUID-6621b732-fade-10dc-2bb9-01002ec416a6_ui_button_save_settings}
    [Update]{.guilabel} ]{.phrase} to save your settings.
:::

You now offer Mollie [Bancontact]{.phrase} as a payment method on the
[checkout page]{.phrase} of your [Gambio]{.phrase} [shop]{.phrase}.
:::
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
##### []{#UUID-44ffec0a-d0da-20b7-9937-84c0701341aa}Enable bank transfers {#enable-bank-transfers .title}
:::

</div>
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-d8b79e3f-288f-4146-2abf-157e61bab90b}About [bank transfers]{.phrase} {#about-bank-transfers .title}
:::

<div>

::: abstract
**Abstract**

Accept payments from 34 countries quickly and easily through SEPA [bank
transfers]{.phrase}.
:::

</div>

</div>
:::

When customers choose to pay through SEPA [bank transfers]{.phrase},
they receive the payment details directly on their screen or through an
e-mail. Customers then log in to their own online banking environment
and transfer the payment from there, when it\'s convenient for them.
Instead of filling out the details by hand, Mollie offers QR-codes to
make paying even easier for your customers and to eliminate error.
Should a customer fill out the wrong bank details, Mollie offers
automatic refunds. Read more on the
[[](https://www.mollie.com/en/payments/bank-transfer){.link
target="_blank"}[]{#UUID-d8b79e3f-288f-4146-2abf-157e61bab90b_url_mollie_bank_transfers_page}Mollie
bank
transfers]{#UUID-d8b79e3f-288f-4146-2abf-157e61bab90b_url_mollie_bank_transfers_page}.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-738db490-0c78-1251-f402-ccaf3ae950d2}Install [bank transfers]{.phrase} {#install-bank-transfers .title}
:::

<div>

::: abstract
**Abstract**

Install [bank transfers]{.phrase} in your [Gambio]{.phrase}
[shop]{.phrase} to offer it in your checkout.
:::

</div>

</div>
:::

Make sure you enable [bank transfers]{.phrase} in your Mollie Dashboard
under
[[]{#UUID-738db490-0c78-1251-f402-ccaf3ae950d2_ui_breadcrumb_payment_methods}
[Settings \> Website profiles \> Payment methods]{.guilabel} ]{.phrase}.

To install [bank transfers]{.phrase} in your [Gambio]{.phrase}
[shop]{.phrase}, follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-738db490-0c78-1251-f402-ccaf3ae950d2_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-738db490-0c78-1251-f402-ccaf3ae950d2_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to [bank transfers]{.phrase}.

    If you see
    [[]{#UUID-738db490-0c78-1251-f402-ccaf3ae950d2_ui_status_payment_method}
    [Disabled]{.guilabel} ]{.phrase} in the
    [[]{#UUID-738db490-0c78-1251-f402-ccaf3ae950d2_ui_column_name_mollie_payment_method_status}
    [Mollie status]{.guilabel} ]{.phrase} column, enable [bank
    transfers]{.phrase} in your Mollie Dashboard before you continue.

4.  Click
    [[]{#UUID-738db490-0c78-1251-f402-ccaf3ae950d2_ui_button_install}
    [Install]{.guilabel} ]{.phrase}.
:::

You have installed [bank transfers]{.phrase} in your [Gambio]{.phrase}
[shop]{.phrase}. It will be displayed as a payment method in your
checkout using default settings.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-6eddd1f0-463b-4b93-2a67-ba5c04efca1d}Configure [bank transfers]{.phrase} {#configure-bank-transfers .title}
:::

<div>

::: abstract
**Abstract**

Control how [bank transfers]{.phrase} looks and behaves in your
[Gambio]{.phrase} [shop]{.phrase}.
:::

</div>

</div>
:::

To configure the settings of your Mollie [bank transfers]{.phrase}
payment method, follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-6eddd1f0-463b-4b93-2a67-ba5c04efca1d_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-6eddd1f0-463b-4b93-2a67-ba5c04efca1d_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to [bank transfers]{.phrase} and click
    [[]{#UUID-6eddd1f0-463b-4b93-2a67-ba5c04efca1d_ui_button_configure}
    [Configure]{.guilabel} ]{.phrase}.

4.  Click [[]{#UUID-6eddd1f0-463b-4b93-2a67-ba5c04efca1d_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase} and configure your settings.

    ::: {.table .table-responsive}
    []{#idm46019176002176}
    **Table 3. Apple Pay settings**

    ::: {.table .table-responsive-contents}
    +-----------------+-----------------+-----------------------------------+
    | Setting         | Default value   | Description                       |
    +=================+=================+===================================+
    | [[]{#UUID-      | Default logo    | Upload the image to be displayed  |
    | 6eddd1f0-463b-4 | imported from   | as the payment method logo on     |
    | b93-2a67-ba5c04 | Mollie          | your checkout page.               |
    | efca1d_fn_payme |                 |                                   |
    | nt_method_logo} |                 |                                   |
    | [L              |                 |                                   |
    | ogo]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-6e    | ---             | Specify the payment method name   |
    | ddd1f0-463b-4b9 |                 | to be displayed on your checkout  |
    | 3-2a67-ba5c04ef |                 | page.                             |
    | ca1d_fn_checkou |                 |                                   |
    | t_display_name} |                 |                                   |
    | [Checkout       |                 |                                   |
    | n               |                 |                                   |
    | ame]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-6     | ---             | Specify additional information to |
    | eddd1f0-463b-4b |                 | be displayed for the payment      |
    | 93-2a67-ba5c04e |                 | method on your checkout page.     |
    | fca1d_fn_checko |                 |                                   |
    | ut_description} |                 |                                   |
    | [Checkout       |                 |                                   |
    | descript        |                 |                                   |
    | ion]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-6ed   | Payments API    | Specify the Mollie API to be used |
    | dd1f0-463b-4b93 |                 | for handling transactions in your |
    | -2a67-ba5c04efc |                 | web shop:                         |
    | a1d_fn_transact |                 |                                   |
    | ion_api_method} |                 | ::: itemizedlist                  |
    | [API            |                 | -   [[]                           |
    | met             |                 | (https://docs.mollie.com/referenc |
    | hod]{.guilabel} |                 | e/v2/payments-api/overview){.link |
    | ]{.phrase}      |                 |     target="_blank"}[]{#UUID-     |
    |                 |                 | 6eddd1f0-463b-4b93-2a67-ba5c04efc |
    |                 |                 | a1d_url_dev_payments_api}Payments |
    |                 |                 |     API                           |
    |                 |                 | ]{#UUID-6eddd1f0-463b-4b93-2a67-b |
    |                 |                 | a5c04efca1d_url_dev_payments_api} |
    |                 |                 |                                   |
    |                 |                 | -   [                             |
    |                 |                 | [](https://docs.mollie.com/refere |
    |                 |                 | nce/v2/orders-api/overview){.link |
    |                 |                 |     target="_blank"}[]{#          |
    |                 |                 | UUID-6eddd1f0-463b-4b93-2a67-ba5c |
    |                 |                 | 04efca1d_url_dev_order_api}Orders |
    |                 |                 |                                   |
    |                 |                 | API]{#UUID-6eddd1f0-463b-4b93-2a6 |
    |                 |                 | 7-ba5c04efca1d_url_dev_order_api} |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                Klarna payment met |
    |                 |                 | hods only support the Orders API. |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | All countries   | Select the countries to be        |
    | 6eddd1f0-463b-4 | supported       | supported by the                  |
    | b93-2a67-ba5c04 |                 | [[]{#UU                           |
    | efca1d_fn_suppo |                 | ID-6eddd1f0-463b-4b93-2a67-ba5c04 |
    | rted_countries} |                 | efca1d_fn_transaction_api_method} |
    | [Allow payment  |                 | [API method]{.guilabel}           |
    | to specific     |                 | ]{.phrase}.                       |
    | countr          |                 |                                   |
    | ies]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | 28              | Specify the length of the order   |
    | 6eddd1f0-463b-4 |                 | expiry period.                    |
    | b93-2a67-ba5c04 |                 |                                   |
    | efca1d_fn_order |                 | ::: {.note style="margin-le       |
    | _expiry_period} |                 | ft: 0.5in; margin-right: 0.5in;"} |
    | [Days to        |                 |                                   |
    | exp             |                 |  -------------------------------- |
    | ire]{.guilabel} |                 | ---- ---------------------------- |
    | ]{.phrase}      |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |        This setting is only avail |
    |                 |                 | able when you use the Orders API. |
    |                 |                 |                                   |
    |                 |                 |  -------------------------------- |
    |                 |                 | ---- ---------------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | ---             | Specify the value to be displayed |
    | 6eddd1f0-463b-4 |                 | in the payment details            |
    | b93-2a67-ba5c04 |                 | description of a transaction      |
    | efca1d_fn_trans |                 | listed on the                     |
    | action_id_type} |                 | [[]{                              |
    | [Transaction    |                 | #UUID-6eddd1f0-463b-4b93-2a67-ba5 |
    | descript        |                 | c04efca1d_ui_breadcrumb_payments} |
    | ion]{.guilabel} |                 | [Transactions \>                  |
    | ]{.phrase}      |                 | Payments]{.guilabel} ]{.phrase}   |
    |                 |                 | page of your Mollie dashboard.    |
    |                 |                 | The following variables are       |
    |                 |                 | available:                        |
    |                 |                 |                                   |
    |                 |                 | ::: itemizedlist                  |
    |                 |                 | -   {orderNumber}                 |
    |                 |                 |                                   |
    |                 |                 | -   {storeName}                   |
    |                 |                 |                                   |
    |                 |                 | -   {customerFirstname}           |
    |                 |                 |                                   |
    |                 |                 | -   {customerLastname}            |
    |                 |                 |                                   |
    |                 |                 | -   {customerCompany}             |
    |                 |                 |                                   |
    |                 |                 | -   {cartNumber}.                 |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                                   |
    |                 |                 |      This setting is only availab |
    |                 |                 | le when you use the Payments API. |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-6     | ---             | Specify an alias that will be     |
    | eddd1f0-463b-4b |                 | shown in the                      |
    | 93-2a67-ba5c04e |                 | [[]{                              |
    | fca1d_fn_order_ |                 | #UUID-6eddd1f0-463b-4b93-2a67-ba5 |
    | overview_alias} |                 | c04efca1d_ui_column_name_product} |
    | [Alias for      |                 | [Product]{.guilabel} ]{.phrase}   |
    | orders          |                 | column the                        |
    | overv           |                 | [[]{#                             |
    | iew]{.guilabel} |                 | UUID-6eddd1f0-463b-4b93-2a67-ba5c |
    | ]{.phrase}      |                 | 04efca1d_ui_page_orders_overview} |
    |                 |                 | [Orders]{.guilabel} ]{.phrase}    |
    |                 |                 | overview page of your             |
    |                 |                 | [Gambio]{.phrase}                 |
    |                 |                 | [dashboard]{.phrase}.             |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-6eddd | 0               | Specify an additional charge for  |
    | 1f0-463b-4b93-2 |                 | a payment transaction in the      |
    | a67-ba5c04efca1 |                 | default currency. If this field   |
    | d_fn_payment_me |                 | is left empty, no surcharge will  |
    | thod_surcharge} |                 | be added.                         |
    | [Surcha         |                 |                                   |
    | rge]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID       | 0               | Specify the order in which        |
    | -6eddd1f0-463b- |                 | payment methods are displayed in  |
    | 4b93-2a67-ba5c0 |                 | your checkout.                    |
    | 4efca1d_fn_disp |                 |                                   |
    | lay_sort_order} |                 | ::: itemizedlist                  |
    | [Sort order of  |                 | -   The default sort order is the |
    | display in      |                 |     order in which payment        |
    | check           |                 |     methods are displayed in your |
    | out]{.guilabel} |                 |     Mollie dashboard.             |
    | ]{.phrase}      |                 |                                   |
    |                 |                 | -   The lowest value is displayed |
    |                 |                 |     first on your checkout page.  |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    :::
    :::

    \

5.  If [bank transfers]{.phrase} aren\'t already activated, activate it
    using the
    [[]{#UUID-6eddd1f0-463b-4b93-2a67-ba5c04efca1d_ui_toggle_enable_payment_method}
    [Enable payment method]{.guilabel} ]{.phrase} toggle.

6.  Click
    [[]{#UUID-6eddd1f0-463b-4b93-2a67-ba5c04efca1d_ui_button_save_settings}
    [Update]{.guilabel} ]{.phrase} to save your settings.
:::

You now offer Mollie [bank transfers]{.phrase} as a payment method on
the [checkout page]{.phrase} of your [Gambio]{.phrase} [shop]{.phrase}.
:::
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
##### []{#UUID-8c2cfefc-1792-02ee-bae3-feca7b57dbe3}Enable Belfius {#enable-belfius .title}
:::

</div>
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-590b039b-325c-194c-9a19-69e9650ba1de}About the [Belfius Pay Button]{.phrase} {#about-the-belfius-pay-button .title}
:::

<div>

::: abstract
**Abstract**

Accept payments with the [Belfius Pay Button]{.phrase}, the online
payment method of one of Belgium\'s biggest banks.
:::

</div>

</div>
:::

If customers choose to pay using the [Belfius Pay Button]{.phrase}, they
can pay through the Belfius smartphone app or through Belfius Direct
Net, an online banking environment. If customers opt for the app, they
first scan a QR-code and then, with payment details already filled in,
they authorise the payment through the app,. If they opt for Belfius
Direct Net, they use a card reader to confirm payment. Following
payment, merchants can process orders immediately because payment is
guaranteed. Read more on the
[[](https://www.mollie.com/en/payments/belfius){.link
target="_blank"}[]{#UUID-590b039b-325c-194c-9a19-69e9650ba1de_url_mollie_belfius_page}Mollie
Belfius Pay
Button]{#UUID-590b039b-325c-194c-9a19-69e9650ba1de_url_mollie_belfius_page}.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-a3e066af-0103-1727-4d91-fd98b2f48830}Install [Belfius Pay Button]{.phrase} {#install-belfius-pay-button .title}
:::

<div>

::: abstract
**Abstract**

Install [Belfius Pay Button]{.phrase} in your [Gambio]{.phrase}
[shop]{.phrase} to offer it in your checkout.
:::

</div>

</div>
:::

Make sure you enable [Belfius Pay Button]{.phrase} in your Mollie
Dashboard under
[[]{#UUID-a3e066af-0103-1727-4d91-fd98b2f48830_ui_breadcrumb_payment_methods}
[Settings \> Website profiles \> Payment methods]{.guilabel} ]{.phrase}.

To install [Belfius Pay Button]{.phrase} in your [Gambio]{.phrase}
[shop]{.phrase}, follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-a3e066af-0103-1727-4d91-fd98b2f48830_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-a3e066af-0103-1727-4d91-fd98b2f48830_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to [Belfius Pay Button]{.phrase}.

    If you see
    [[]{#UUID-a3e066af-0103-1727-4d91-fd98b2f48830_ui_status_payment_method}
    [Disabled]{.guilabel} ]{.phrase} in the
    [[]{#UUID-a3e066af-0103-1727-4d91-fd98b2f48830_ui_column_name_mollie_payment_method_status}
    [Mollie status]{.guilabel} ]{.phrase} column, enable [Belfius Pay
    Button]{.phrase} in your Mollie Dashboard before you continue.

4.  Click
    [[]{#UUID-a3e066af-0103-1727-4d91-fd98b2f48830_ui_button_install}
    [Install]{.guilabel} ]{.phrase}.
:::

You have installed [Belfius Pay Button]{.phrase} in your
[Gambio]{.phrase} [shop]{.phrase}. It will be displayed as a payment
method in your checkout using default settings.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-51355f76-cb96-6b0f-57ae-5dfc2d314d6e}Configure the [Belfius Pay Button]{.phrase} {#configure-the-belfius-pay-button .title}
:::

<div>

::: abstract
**Abstract**

Control how the [Belfius Pay Button]{.phrase} looks and behaves in your
[Gambio]{.phrase} [shop]{.phrase}.
:::

</div>

</div>
:::

To configure the settings of your Mollie [Belfius Pay Button]{.phrase}
payment method, follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-51355f76-cb96-6b0f-57ae-5dfc2d314d6e_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-51355f76-cb96-6b0f-57ae-5dfc2d314d6e_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to [Belfius Pay Button]{.phrase} and click
    [[]{#UUID-51355f76-cb96-6b0f-57ae-5dfc2d314d6e_ui_button_configure}
    [Configure]{.guilabel} ]{.phrase}.

4.  Click [[]{#UUID-51355f76-cb96-6b0f-57ae-5dfc2d314d6e_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase} and configure your settings.

    ::: {.table .table-responsive}
    []{#idm46019175405248}
    **Table 4. Apple Pay settings**

    ::: {.table .table-responsive-contents}
    +-----------------+-----------------+-----------------------------------+
    | Setting         | Default value   | Description                       |
    +=================+=================+===================================+
    | [[]{#UUID-      | Default logo    | Upload the image to be displayed  |
    | 51355f76-cb96-6 | imported from   | as the payment method logo on     |
    | b0f-57ae-5dfc2d | Mollie          | your checkout page.               |
    | 314d6e_fn_payme |                 |                                   |
    | nt_method_logo} |                 |                                   |
    | [L              |                 |                                   |
    | ogo]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-51    | ---             | Specify the payment method name   |
    | 355f76-cb96-6b0 |                 | to be displayed on your checkout  |
    | f-57ae-5dfc2d31 |                 | page.                             |
    | 4d6e_fn_checkou |                 |                                   |
    | t_display_name} |                 |                                   |
    | [Checkout       |                 |                                   |
    | n               |                 |                                   |
    | ame]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-5     | ---             | Specify additional information to |
    | 1355f76-cb96-6b |                 | be displayed for the payment      |
    | 0f-57ae-5dfc2d3 |                 | method on your checkout page.     |
    | 14d6e_fn_checko |                 |                                   |
    | ut_description} |                 |                                   |
    | [Checkout       |                 |                                   |
    | descript        |                 |                                   |
    | ion]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-513   | Payments API    | Specify the Mollie API to be used |
    | 55f76-cb96-6b0f |                 | for handling transactions in your |
    | -57ae-5dfc2d314 |                 | web shop:                         |
    | d6e_fn_transact |                 |                                   |
    | ion_api_method} |                 | ::: itemizedlist                  |
    | [API            |                 | -   [[]                           |
    | met             |                 | (https://docs.mollie.com/referenc |
    | hod]{.guilabel} |                 | e/v2/payments-api/overview){.link |
    | ]{.phrase}      |                 |     target="_blank"}[]{#UUID-     |
    |                 |                 | 51355f76-cb96-6b0f-57ae-5dfc2d314 |
    |                 |                 | d6e_url_dev_payments_api}Payments |
    |                 |                 |     API                           |
    |                 |                 | ]{#UUID-51355f76-cb96-6b0f-57ae-5 |
    |                 |                 | dfc2d314d6e_url_dev_payments_api} |
    |                 |                 |                                   |
    |                 |                 | -   [                             |
    |                 |                 | [](https://docs.mollie.com/refere |
    |                 |                 | nce/v2/orders-api/overview){.link |
    |                 |                 |     target="_blank"}[]{#          |
    |                 |                 | UUID-51355f76-cb96-6b0f-57ae-5dfc |
    |                 |                 | 2d314d6e_url_dev_order_api}Orders |
    |                 |                 |                                   |
    |                 |                 | API]{#UUID-51355f76-cb96-6b0f-57a |
    |                 |                 | e-5dfc2d314d6e_url_dev_order_api} |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                Klarna payment met |
    |                 |                 | hods only support the Orders API. |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | All countries   | Select the countries to be        |
    | 51355f76-cb96-6 | supported       | supported by the                  |
    | b0f-57ae-5dfc2d |                 | [[]{#UU                           |
    | 314d6e_fn_suppo |                 | ID-51355f76-cb96-6b0f-57ae-5dfc2d |
    | rted_countries} |                 | 314d6e_fn_transaction_api_method} |
    | [Allow payment  |                 | [API method]{.guilabel}           |
    | to specific     |                 | ]{.phrase}.                       |
    | countr          |                 |                                   |
    | ies]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | 28              | Specify the length of the order   |
    | 51355f76-cb96-6 |                 | expiry period.                    |
    | b0f-57ae-5dfc2d |                 |                                   |
    | 314d6e_fn_order |                 | ::: {.note style="margin-le       |
    | _expiry_period} |                 | ft: 0.5in; margin-right: 0.5in;"} |
    | [Days to        |                 |                                   |
    | exp             |                 |  -------------------------------- |
    | ire]{.guilabel} |                 | ---- ---------------------------- |
    | ]{.phrase}      |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |        This setting is only avail |
    |                 |                 | able when you use the Orders API. |
    |                 |                 |                                   |
    |                 |                 |  -------------------------------- |
    |                 |                 | ---- ---------------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | ---             | Specify the value to be displayed |
    | 51355f76-cb96-6 |                 | in the payment details            |
    | b0f-57ae-5dfc2d |                 | description of a transaction      |
    | 314d6e_fn_trans |                 | listed on the                     |
    | action_id_type} |                 | [[]{                              |
    | [Transaction    |                 | #UUID-51355f76-cb96-6b0f-57ae-5df |
    | descript        |                 | c2d314d6e_ui_breadcrumb_payments} |
    | ion]{.guilabel} |                 | [Transactions \>                  |
    | ]{.phrase}      |                 | Payments]{.guilabel} ]{.phrase}   |
    |                 |                 | page of your Mollie dashboard.    |
    |                 |                 | The following variables are       |
    |                 |                 | available:                        |
    |                 |                 |                                   |
    |                 |                 | ::: itemizedlist                  |
    |                 |                 | -   {orderNumber}                 |
    |                 |                 |                                   |
    |                 |                 | -   {storeName}                   |
    |                 |                 |                                   |
    |                 |                 | -   {customerFirstname}           |
    |                 |                 |                                   |
    |                 |                 | -   {customerLastname}            |
    |                 |                 |                                   |
    |                 |                 | -   {customerCompany}             |
    |                 |                 |                                   |
    |                 |                 | -   {cartNumber}.                 |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                                   |
    |                 |                 |      This setting is only availab |
    |                 |                 | le when you use the Payments API. |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-5     | ---             | Specify an alias that will be     |
    | 1355f76-cb96-6b |                 | shown in the                      |
    | 0f-57ae-5dfc2d3 |                 | [[]{                              |
    | 14d6e_fn_order_ |                 | #UUID-51355f76-cb96-6b0f-57ae-5df |
    | overview_alias} |                 | c2d314d6e_ui_column_name_product} |
    | [Alias for      |                 | [Product]{.guilabel} ]{.phrase}   |
    | orders          |                 | column the                        |
    | overv           |                 | [[]{#                             |
    | iew]{.guilabel} |                 | UUID-51355f76-cb96-6b0f-57ae-5dfc |
    | ]{.phrase}      |                 | 2d314d6e_ui_page_orders_overview} |
    |                 |                 | [Orders]{.guilabel} ]{.phrase}    |
    |                 |                 | overview page of your             |
    |                 |                 | [Gambio]{.phrase}                 |
    |                 |                 | [dashboard]{.phrase}.             |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-51355 | 0               | Specify an additional charge for  |
    | f76-cb96-6b0f-5 |                 | a payment transaction in the      |
    | 7ae-5dfc2d314d6 |                 | default currency. If this field   |
    | e_fn_payment_me |                 | is left empty, no surcharge will  |
    | thod_surcharge} |                 | be added.                         |
    | [Surcha         |                 |                                   |
    | rge]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID       | 0               | Specify the order in which        |
    | -51355f76-cb96- |                 | payment methods are displayed in  |
    | 6b0f-57ae-5dfc2 |                 | your checkout.                    |
    | d314d6e_fn_disp |                 |                                   |
    | lay_sort_order} |                 | ::: itemizedlist                  |
    | [Sort order of  |                 | -   The default sort order is the |
    | display in      |                 |     order in which payment        |
    | check           |                 |     methods are displayed in your |
    | out]{.guilabel} |                 |     Mollie dashboard.             |
    | ]{.phrase}      |                 |                                   |
    |                 |                 | -   The lowest value is displayed |
    |                 |                 |     first on your checkout page.  |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    :::
    :::

    \

5.  If the [Belfius Pay Button]{.phrase} isn\'t already activated,
    activate it using the
    [[]{#UUID-51355f76-cb96-6b0f-57ae-5dfc2d314d6e_ui_toggle_enable_payment_method}
    [Enable payment method]{.guilabel} ]{.phrase} toggle.

6.  Click
    [[]{#UUID-51355f76-cb96-6b0f-57ae-5dfc2d314d6e_ui_button_save_settings}
    [Update]{.guilabel} ]{.phrase} to save your settings.
:::

You now offer the Mollie [Belfius Pay Button]{.phrase} as a payment
method on the [checkout page]{.phrase} of your [Gambio]{.phrase}
[shop]{.phrase}.
:::
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
##### []{#UUID-b541e37c-e891-164d-0aaf-b0441b17cb9a}Enable credit cards {#enable-credit-cards .title}
:::

</div>
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-6c39d7ba-2373-f991-086c-97cbd5c508aa}About [credit cards]{.phrase} {#about-credit-cards .title}
:::

<div>

::: abstract
**Abstract**

[credit cards]{.phrase} lets your customers make online purchases in
Safari without having to create an account, enter card details, or fill
out lengthy forms.
:::

</div>

</div>
:::

All your customer needs to use [credit cards]{.phrase} with Mollie is a
credit card, an [Apple
ID](https://support.apple.com/en-us/HT211687){.link target="_blank"},
and the Safari web browser. After they select [credit cards]{.phrase} as
their payment method, all they have to do is verify their identity with
their Touch or Face ID, or their Apple ID. Your customer\'s credit card
details are stored in their Apple account. [credit cards]{.phrase} takes
care of the rest. Read more on the
[[](https://www.mollie.com/en/payments/credit-card){.link
target="_blank"}[]{#UUID-6c39d7ba-2373-f991-086c-97cbd5c508aa_url_mollie_credit_cards_page}Mollie
credit
cards]{#UUID-6c39d7ba-2373-f991-086c-97cbd5c508aa_url_mollie_credit_cards_page}.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-ff99f878-6ba8-2515-7692-cbb56d35d67b}Install [credit cards]{.phrase} {#install-credit-cards .title}
:::

<div>

::: abstract
**Abstract**

Install [credit cards]{.phrase} in your [Gambio]{.phrase}
[shop]{.phrase} to offer it in your checkout.
:::

</div>

</div>
:::

Make sure you enable [credit cards]{.phrase} in your Mollie Dashboard
under
[[]{#UUID-ff99f878-6ba8-2515-7692-cbb56d35d67b_ui_breadcrumb_payment_methods}
[Settings \> Website profiles \> Payment methods]{.guilabel} ]{.phrase}.

To install [credit cards]{.phrase} in your [Gambio]{.phrase}
[shop]{.phrase}, follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-ff99f878-6ba8-2515-7692-cbb56d35d67b_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-ff99f878-6ba8-2515-7692-cbb56d35d67b_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to [credit cards]{.phrase}.

    If you see
    [[]{#UUID-ff99f878-6ba8-2515-7692-cbb56d35d67b_ui_status_payment_method}
    [Disabled]{.guilabel} ]{.phrase} in the
    [[]{#UUID-ff99f878-6ba8-2515-7692-cbb56d35d67b_ui_column_name_mollie_payment_method_status}
    [Mollie status]{.guilabel} ]{.phrase} column, enable [credit
    cards]{.phrase} in your Mollie Dashboard before you continue.

4.  Click
    [[]{#UUID-ff99f878-6ba8-2515-7692-cbb56d35d67b_ui_button_install}
    [Install]{.guilabel} ]{.phrase}.
:::

You have installed [credit cards]{.phrase} in your [Gambio]{.phrase}
[shop]{.phrase}. It will be displayed as a payment method in your
checkout using default settings.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-1ce03ddb-eb74-7772-af6e-36933d0c623f}Configure [credit cards]{.phrase} {#configure-credit-cards .title}
:::

<div>

::: abstract
**Abstract**

Control how [credit cards]{.phrase} looks and behaves in your
[Gambio]{.phrase} [shop]{.phrase}.
:::

</div>

</div>
:::

To configure the settings of your Mollie [credit cards]{.phrase} payment
method, follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-1ce03ddb-eb74-7772-af6e-36933d0c623f_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-1ce03ddb-eb74-7772-af6e-36933d0c623f_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to [credit cards]{.phrase} and click
    [[]{#UUID-1ce03ddb-eb74-7772-af6e-36933d0c623f_ui_button_configure}
    [Configure]{.guilabel} ]{.phrase}.

4.  Click [[]{#UUID-1ce03ddb-eb74-7772-af6e-36933d0c623f_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase} and configure your settings.

    ::: {.table .table-responsive}
    []{#idm46019175290480}
    **Table 5. Apple Pay settings**

    ::: {.table .table-responsive-contents}
    +-----------------+-----------------+-----------------------------------+
    | Setting         | Default value   | Description                       |
    +=================+=================+===================================+
    | [[]{#UUID-      | Default logo    | Upload the image to be displayed  |
    | 1ce03ddb-eb74-7 | imported from   | as the payment method logo on     |
    | 772-af6e-36933d | Mollie          | your checkout page.               |
    | 0c623f_fn_payme |                 |                                   |
    | nt_method_logo} |                 |                                   |
    | [L              |                 |                                   |
    | ogo]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-1c    | ---             | Specify the payment method name   |
    | e03ddb-eb74-777 |                 | to be displayed on your checkout  |
    | 2-af6e-36933d0c |                 | page.                             |
    | 623f_fn_checkou |                 |                                   |
    | t_display_name} |                 |                                   |
    | [Checkout       |                 |                                   |
    | n               |                 |                                   |
    | ame]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-1     | ---             | Specify additional information to |
    | ce03ddb-eb74-77 |                 | be displayed for the payment      |
    | 72-af6e-36933d0 |                 | method on your checkout page.     |
    | c623f_fn_checko |                 |                                   |
    | ut_description} |                 |                                   |
    | [Checkout       |                 |                                   |
    | descript        |                 |                                   |
    | ion]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-1ce   | Payments API    | Specify the Mollie API to be used |
    | 03ddb-eb74-7772 |                 | for handling transactions in your |
    | -af6e-36933d0c6 |                 | web shop:                         |
    | 23f_fn_transact |                 |                                   |
    | ion_api_method} |                 | ::: itemizedlist                  |
    | [API            |                 | -   [[]                           |
    | met             |                 | (https://docs.mollie.com/referenc |
    | hod]{.guilabel} |                 | e/v2/payments-api/overview){.link |
    | ]{.phrase}      |                 |     target="_blank"}[]{#UUID-     |
    |                 |                 | 1ce03ddb-eb74-7772-af6e-36933d0c6 |
    |                 |                 | 23f_url_dev_payments_api}Payments |
    |                 |                 |     API                           |
    |                 |                 | ]{#UUID-1ce03ddb-eb74-7772-af6e-3 |
    |                 |                 | 6933d0c623f_url_dev_payments_api} |
    |                 |                 |                                   |
    |                 |                 | -   [                             |
    |                 |                 | [](https://docs.mollie.com/refere |
    |                 |                 | nce/v2/orders-api/overview){.link |
    |                 |                 |     target="_blank"}[]{#          |
    |                 |                 | UUID-1ce03ddb-eb74-7772-af6e-3693 |
    |                 |                 | 3d0c623f_url_dev_order_api}Orders |
    |                 |                 |                                   |
    |                 |                 | API]{#UUID-1ce03ddb-eb74-7772-af6 |
    |                 |                 | e-36933d0c623f_url_dev_order_api} |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                Klarna payment met |
    |                 |                 | hods only support the Orders API. |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | All countries   | Select the countries to be        |
    | 1ce03ddb-eb74-7 | supported       | supported by the                  |
    | 772-af6e-36933d |                 | [[]{#UU                           |
    | 0c623f_fn_suppo |                 | ID-1ce03ddb-eb74-7772-af6e-36933d |
    | rted_countries} |                 | 0c623f_fn_transaction_api_method} |
    | [Allow payment  |                 | [API method]{.guilabel}           |
    | to specific     |                 | ]{.phrase}.                       |
    | countr          |                 |                                   |
    | ies]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | 28              | Specify the length of the order   |
    | 1ce03ddb-eb74-7 |                 | expiry period.                    |
    | 772-af6e-36933d |                 |                                   |
    | 0c623f_fn_order |                 | ::: {.note style="margin-le       |
    | _expiry_period} |                 | ft: 0.5in; margin-right: 0.5in;"} |
    | [Days to        |                 |                                   |
    | exp             |                 |  -------------------------------- |
    | ire]{.guilabel} |                 | ---- ---------------------------- |
    | ]{.phrase}      |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |        This setting is only avail |
    |                 |                 | able when you use the Orders API. |
    |                 |                 |                                   |
    |                 |                 |  -------------------------------- |
    |                 |                 | ---- ---------------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | ---             | Specify the value to be displayed |
    | 1ce03ddb-eb74-7 |                 | in the payment details            |
    | 772-af6e-36933d |                 | description of a transaction      |
    | 0c623f_fn_trans |                 | listed on the                     |
    | action_id_type} |                 | [[]{                              |
    | [Transaction    |                 | #UUID-1ce03ddb-eb74-7772-af6e-369 |
    | descript        |                 | 33d0c623f_ui_breadcrumb_payments} |
    | ion]{.guilabel} |                 | [Transactions \>                  |
    | ]{.phrase}      |                 | Payments]{.guilabel} ]{.phrase}   |
    |                 |                 | page of your Mollie dashboard.    |
    |                 |                 | The following variables are       |
    |                 |                 | available:                        |
    |                 |                 |                                   |
    |                 |                 | ::: itemizedlist                  |
    |                 |                 | -   {orderNumber}                 |
    |                 |                 |                                   |
    |                 |                 | -   {storeName}                   |
    |                 |                 |                                   |
    |                 |                 | -   {customerFirstname}           |
    |                 |                 |                                   |
    |                 |                 | -   {customerLastname}            |
    |                 |                 |                                   |
    |                 |                 | -   {customerCompany}             |
    |                 |                 |                                   |
    |                 |                 | -   {cartNumber}.                 |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                                   |
    |                 |                 |      This setting is only availab |
    |                 |                 | le when you use the Payments API. |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-1     | ---             | Specify an alias that will be     |
    | ce03ddb-eb74-77 |                 | shown in the                      |
    | 72-af6e-36933d0 |                 | [[]{                              |
    | c623f_fn_order_ |                 | #UUID-1ce03ddb-eb74-7772-af6e-369 |
    | overview_alias} |                 | 33d0c623f_ui_column_name_product} |
    | [Alias for      |                 | [Product]{.guilabel} ]{.phrase}   |
    | orders          |                 | column the                        |
    | overv           |                 | [[]{#                             |
    | iew]{.guilabel} |                 | UUID-1ce03ddb-eb74-7772-af6e-3693 |
    | ]{.phrase}      |                 | 3d0c623f_ui_page_orders_overview} |
    |                 |                 | [Orders]{.guilabel} ]{.phrase}    |
    |                 |                 | overview page of your             |
    |                 |                 | [Gambio]{.phrase}                 |
    |                 |                 | [dashboard]{.phrase}.             |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-1ce03 | 0               | Specify an additional charge for  |
    | ddb-eb74-7772-a |                 | a payment transaction in the      |
    | f6e-36933d0c623 |                 | default currency. If this field   |
    | f_fn_payment_me |                 | is left empty, no surcharge will  |
    | thod_surcharge} |                 | be added.                         |
    | [Surcha         |                 |                                   |
    | rge]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID       | 0               | Specify the order in which        |
    | -1ce03ddb-eb74- |                 | payment methods are displayed in  |
    | 7772-af6e-36933 |                 | your checkout.                    |
    | d0c623f_fn_disp |                 |                                   |
    | lay_sort_order} |                 | ::: itemizedlist                  |
    | [Sort order of  |                 | -   The default sort order is the |
    | display in      |                 |     order in which payment        |
    | check           |                 |     methods are displayed in your |
    | out]{.guilabel} |                 |     Mollie dashboard.             |
    | ]{.phrase}      |                 |                                   |
    |                 |                 | -   The lowest value is displayed |
    |                 |                 |     first on your checkout page.  |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    :::
    :::

    \

5.  If [credit cards]{.phrase} isn\'t already activated, activate it
    using the
    [[]{#UUID-1ce03ddb-eb74-7772-af6e-36933d0c623f_ui_toggle_enable_payment_method}
    [Enable payment method]{.guilabel} ]{.phrase} toggle.

6.  Click
    [[]{#UUID-1ce03ddb-eb74-7772-af6e-36933d0c623f_ui_button_save_settings}
    [Update]{.guilabel} ]{.phrase} to save your settings.
:::

You now offer Mollie [credit cards]{.phrase} as a payment method on the
[checkout page]{.phrase} of your [Gambio]{.phrase} [shop]{.phrase}.
:::
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
##### []{#UUID-8df46203-d1d8-b423-b3af-fd77cea0e1b5}Enable EPS {#enable-eps .title}
:::

</div>
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-acfdcb80-e285-b20a-3803-c7f24be2ca24}About [EPS]{.phrase} {#about-eps .title}
:::

<div>

::: abstract
**Abstract**

The Electronic Payment Standard ([EPS]{.phrase}), developed by various
Austrian banks, is the most important bank transfer payment method in
Austria .
:::

</div>

</div>
:::

With [EPS]{.phrase}, your customer selects their bank from a list of
participating banks, after which they log in to its online banking
environment to verify that the payment details are correct and to
authorise payment. Following authorisation, they receive confirmation
and their order is dispatched. Read more on the
[[](https://www.mollie.com/en/payments/eps){.link
target="_blank"}[]{#UUID-acfdcb80-e285-b20a-3803-c7f24be2ca24_url_mollie_eps_page}Mollie
EPS]{#UUID-acfdcb80-e285-b20a-3803-c7f24be2ca24_url_mollie_eps_page}.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-1f56a426-6cdd-250d-42a9-fd4acf0787d5}Install [EPS]{.phrase} {#install-eps .title}
:::

<div>

::: abstract
**Abstract**

Install [EPS]{.phrase} in your [Gambio]{.phrase} [shop]{.phrase} to
offer it in your checkout.
:::

</div>

</div>
:::

Make sure you enable [EPS]{.phrase} in your Mollie Dashboard under
[[]{#UUID-1f56a426-6cdd-250d-42a9-fd4acf0787d5_ui_breadcrumb_payment_methods}
[Settings \> Website profiles \> Payment methods]{.guilabel} ]{.phrase}.

To install [EPS]{.phrase} in your [Gambio]{.phrase} [shop]{.phrase},
follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-1f56a426-6cdd-250d-42a9-fd4acf0787d5_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-1f56a426-6cdd-250d-42a9-fd4acf0787d5_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to [EPS]{.phrase}.

    If you see
    [[]{#UUID-1f56a426-6cdd-250d-42a9-fd4acf0787d5_ui_status_payment_method}
    [Disabled]{.guilabel} ]{.phrase} in the
    [[]{#UUID-1f56a426-6cdd-250d-42a9-fd4acf0787d5_ui_column_name_mollie_payment_method_status}
    [Mollie status]{.guilabel} ]{.phrase} column, enable [EPS]{.phrase}
    in your Mollie Dashboard before you continue.

4.  Click
    [[]{#UUID-1f56a426-6cdd-250d-42a9-fd4acf0787d5_ui_button_install}
    [Install]{.guilabel} ]{.phrase}.
:::

You have installed [EPS]{.phrase} in your [Gambio]{.phrase}
[shop]{.phrase}. It will be displayed as a payment method in your
checkout using default settings.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-d4869a54-6e2f-f9b8-3797-1eb82e7e49c4}Configure [EPS]{.phrase} {#configure-eps .title}
:::

<div>

::: abstract
**Abstract**

Control how [EPS]{.phrase} looks and behaves in your [Gambio]{.phrase}
[shop]{.phrase}.
:::

</div>

</div>
:::

To configure the settings of your Mollie [EPS]{.phrase} payment method,
follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-d4869a54-6e2f-f9b8-3797-1eb82e7e49c4_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-d4869a54-6e2f-f9b8-3797-1eb82e7e49c4_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to [EPS]{.phrase} and click
    [[]{#UUID-d4869a54-6e2f-f9b8-3797-1eb82e7e49c4_ui_button_configure}
    [Configure]{.guilabel} ]{.phrase}.

4.  Click [[]{#UUID-d4869a54-6e2f-f9b8-3797-1eb82e7e49c4_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase} and configure your settings.

    ::: {.table .table-responsive}
    []{#idm46019175176544}
    **Table 6. Apple Pay settings**

    ::: {.table .table-responsive-contents}
    +-----------------+-----------------+-----------------------------------+
    | Setting         | Default value   | Description                       |
    +=================+=================+===================================+
    | [[]{#UUID-      | Default logo    | Upload the image to be displayed  |
    | d4869a54-6e2f-f | imported from   | as the payment method logo on     |
    | 9b8-3797-1eb82e | Mollie          | your checkout page.               |
    | 7e49c4_fn_payme |                 |                                   |
    | nt_method_logo} |                 |                                   |
    | [L              |                 |                                   |
    | ogo]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-d4    | ---             | Specify the payment method name   |
    | 869a54-6e2f-f9b |                 | to be displayed on your checkout  |
    | 8-3797-1eb82e7e |                 | page.                             |
    | 49c4_fn_checkou |                 |                                   |
    | t_display_name} |                 |                                   |
    | [Checkout       |                 |                                   |
    | n               |                 |                                   |
    | ame]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-d     | ---             | Specify additional information to |
    | 4869a54-6e2f-f9 |                 | be displayed for the payment      |
    | b8-3797-1eb82e7 |                 | method on your checkout page.     |
    | e49c4_fn_checko |                 |                                   |
    | ut_description} |                 |                                   |
    | [Checkout       |                 |                                   |
    | descript        |                 |                                   |
    | ion]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-d48   | Payments API    | Specify the Mollie API to be used |
    | 69a54-6e2f-f9b8 |                 | for handling transactions in your |
    | -3797-1eb82e7e4 |                 | web shop:                         |
    | 9c4_fn_transact |                 |                                   |
    | ion_api_method} |                 | ::: itemizedlist                  |
    | [API            |                 | -   [[]                           |
    | met             |                 | (https://docs.mollie.com/referenc |
    | hod]{.guilabel} |                 | e/v2/payments-api/overview){.link |
    | ]{.phrase}      |                 |     target="_blank"}[]{#UUID-     |
    |                 |                 | d4869a54-6e2f-f9b8-3797-1eb82e7e4 |
    |                 |                 | 9c4_url_dev_payments_api}Payments |
    |                 |                 |     API                           |
    |                 |                 | ]{#UUID-d4869a54-6e2f-f9b8-3797-1 |
    |                 |                 | eb82e7e49c4_url_dev_payments_api} |
    |                 |                 |                                   |
    |                 |                 | -   [                             |
    |                 |                 | [](https://docs.mollie.com/refere |
    |                 |                 | nce/v2/orders-api/overview){.link |
    |                 |                 |     target="_blank"}[]{#          |
    |                 |                 | UUID-d4869a54-6e2f-f9b8-3797-1eb8 |
    |                 |                 | 2e7e49c4_url_dev_order_api}Orders |
    |                 |                 |                                   |
    |                 |                 | API]{#UUID-d4869a54-6e2f-f9b8-379 |
    |                 |                 | 7-1eb82e7e49c4_url_dev_order_api} |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                Klarna payment met |
    |                 |                 | hods only support the Orders API. |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | All countries   | Select the countries to be        |
    | d4869a54-6e2f-f | supported       | supported by the                  |
    | 9b8-3797-1eb82e |                 | [[]{#UU                           |
    | 7e49c4_fn_suppo |                 | ID-d4869a54-6e2f-f9b8-3797-1eb82e |
    | rted_countries} |                 | 7e49c4_fn_transaction_api_method} |
    | [Allow payment  |                 | [API method]{.guilabel}           |
    | to specific     |                 | ]{.phrase}.                       |
    | countr          |                 |                                   |
    | ies]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | 28              | Specify the length of the order   |
    | d4869a54-6e2f-f |                 | expiry period.                    |
    | 9b8-3797-1eb82e |                 |                                   |
    | 7e49c4_fn_order |                 | ::: {.note style="margin-le       |
    | _expiry_period} |                 | ft: 0.5in; margin-right: 0.5in;"} |
    | [Days to        |                 |                                   |
    | exp             |                 |  -------------------------------- |
    | ire]{.guilabel} |                 | ---- ---------------------------- |
    | ]{.phrase}      |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |        This setting is only avail |
    |                 |                 | able when you use the Orders API. |
    |                 |                 |                                   |
    |                 |                 |  -------------------------------- |
    |                 |                 | ---- ---------------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | ---             | Specify the value to be displayed |
    | d4869a54-6e2f-f |                 | in the payment details            |
    | 9b8-3797-1eb82e |                 | description of a transaction      |
    | 7e49c4_fn_trans |                 | listed on the                     |
    | action_id_type} |                 | [[]{                              |
    | [Transaction    |                 | #UUID-d4869a54-6e2f-f9b8-3797-1eb |
    | descript        |                 | 82e7e49c4_ui_breadcrumb_payments} |
    | ion]{.guilabel} |                 | [Transactions \>                  |
    | ]{.phrase}      |                 | Payments]{.guilabel} ]{.phrase}   |
    |                 |                 | page of your Mollie dashboard.    |
    |                 |                 | The following variables are       |
    |                 |                 | available:                        |
    |                 |                 |                                   |
    |                 |                 | ::: itemizedlist                  |
    |                 |                 | -   {orderNumber}                 |
    |                 |                 |                                   |
    |                 |                 | -   {storeName}                   |
    |                 |                 |                                   |
    |                 |                 | -   {customerFirstname}           |
    |                 |                 |                                   |
    |                 |                 | -   {customerLastname}            |
    |                 |                 |                                   |
    |                 |                 | -   {customerCompany}             |
    |                 |                 |                                   |
    |                 |                 | -   {cartNumber}.                 |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                                   |
    |                 |                 |      This setting is only availab |
    |                 |                 | le when you use the Payments API. |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-d     | ---             | Specify an alias that will be     |
    | 4869a54-6e2f-f9 |                 | shown in the                      |
    | b8-3797-1eb82e7 |                 | [[]{                              |
    | e49c4_fn_order_ |                 | #UUID-d4869a54-6e2f-f9b8-3797-1eb |
    | overview_alias} |                 | 82e7e49c4_ui_column_name_product} |
    | [Alias for      |                 | [Product]{.guilabel} ]{.phrase}   |
    | orders          |                 | column the                        |
    | overv           |                 | [[]{#                             |
    | iew]{.guilabel} |                 | UUID-d4869a54-6e2f-f9b8-3797-1eb8 |
    | ]{.phrase}      |                 | 2e7e49c4_ui_page_orders_overview} |
    |                 |                 | [Orders]{.guilabel} ]{.phrase}    |
    |                 |                 | overview page of your             |
    |                 |                 | [Gambio]{.phrase}                 |
    |                 |                 | [dashboard]{.phrase}.             |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-d4869 | 0               | Specify an additional charge for  |
    | a54-6e2f-f9b8-3 |                 | a payment transaction in the      |
    | 797-1eb82e7e49c |                 | default currency. If this field   |
    | 4_fn_payment_me |                 | is left empty, no surcharge will  |
    | thod_surcharge} |                 | be added.                         |
    | [Surcha         |                 |                                   |
    | rge]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID       | 0               | Specify the order in which        |
    | -d4869a54-6e2f- |                 | payment methods are displayed in  |
    | f9b8-3797-1eb82 |                 | your checkout.                    |
    | e7e49c4_fn_disp |                 |                                   |
    | lay_sort_order} |                 | ::: itemizedlist                  |
    | [Sort order of  |                 | -   The default sort order is the |
    | display in      |                 |     order in which payment        |
    | check           |                 |     methods are displayed in your |
    | out]{.guilabel} |                 |     Mollie dashboard.             |
    | ]{.phrase}      |                 |                                   |
    |                 |                 | -   The lowest value is displayed |
    |                 |                 |     first on your checkout page.  |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    :::
    :::

    \

5.  If [EPS]{.phrase} isn\'t already activated, activate it using the
    [[]{#UUID-d4869a54-6e2f-f9b8-3797-1eb82e7e49c4_ui_toggle_enable_payment_method}
    [Enable payment method]{.guilabel} ]{.phrase} toggle.

6.  Click
    [[]{#UUID-d4869a54-6e2f-f9b8-3797-1eb82e7e49c4_ui_button_save_settings}
    [Update]{.guilabel} ]{.phrase} to save your settings.
:::

You now offer Mollie [EPS]{.phrase} as a payment method on the [checkout
page]{.phrase} of your [Gambio]{.phrase} [shop]{.phrase}.
:::
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
##### []{#UUID-56ffb970-c87d-1adb-2e43-1ba19db0d81f}Enable Giropay {#enable-giropay .title}
:::

</div>
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-f491f1bb-7580-cde0-a617-c05536f6308c}About [Giropay]{.phrase} {#about-giropay .title}
:::

<div>

::: abstract
**Abstract**

[Giropay]{.phrase} is a trusted and popular bank transfer payment method
in Germany. More than 1,500 German banks participate.
:::

</div>

</div>
:::

With [Giropay]{.phrase}, your customer selects their bank from a list of
participating banks, after which they log in to its online banking
environment to verify that the payment details are correct and to
authorise payment. Following authorisation, they receive confirmation
and their order is dispatched. Read more on the
[[](https://www.mollie.com/en/payments/giropay){.link
target="_blank"}[]{#UUID-f491f1bb-7580-cde0-a617-c05536f6308c_url_mollie_giropay_page}Mollie
Giropay]{#UUID-f491f1bb-7580-cde0-a617-c05536f6308c_url_mollie_giropay_page}.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-9b200734-4d7d-30e0-b6f4-3e14d9590b03}Install [Giropay]{.phrase} {#install-giropay .title}
:::

<div>

::: abstract
**Abstract**

Install [Giropay]{.phrase} in your [Gambio]{.phrase} [shop]{.phrase} to
offer it in your checkout.
:::

</div>

</div>
:::

Make sure you enable [Giropay]{.phrase} in your Mollie Dashboard under
[[]{#UUID-9b200734-4d7d-30e0-b6f4-3e14d9590b03_ui_breadcrumb_payment_methods}
[Settings \> Website profiles \> Payment methods]{.guilabel} ]{.phrase}.

To install [Giropay]{.phrase} in your [Gambio]{.phrase} [shop]{.phrase},
follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-9b200734-4d7d-30e0-b6f4-3e14d9590b03_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-9b200734-4d7d-30e0-b6f4-3e14d9590b03_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to [Giropay]{.phrase}.

    If you see
    [[]{#UUID-9b200734-4d7d-30e0-b6f4-3e14d9590b03_ui_status_payment_method}
    [Disabled]{.guilabel} ]{.phrase} in the
    [[]{#UUID-9b200734-4d7d-30e0-b6f4-3e14d9590b03_ui_column_name_mollie_payment_method_status}
    [Mollie status]{.guilabel} ]{.phrase} column, enable
    [Giropay]{.phrase} in your Mollie Dashboard before you continue.

4.  Click
    [[]{#UUID-9b200734-4d7d-30e0-b6f4-3e14d9590b03_ui_button_install}
    [Install]{.guilabel} ]{.phrase}.
:::

You have installed [Giropay]{.phrase} in your [Gambio]{.phrase}
[shop]{.phrase}. It will be displayed as a payment method in your
checkout using default settings.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-330591e7-0b08-25ac-bfe1-389b6299c168}Configure [Giropay]{.phrase} {#configure-giropay .title}
:::

<div>

::: abstract
**Abstract**

Control how [Giropay]{.phrase} looks and behaves in your
[Gambio]{.phrase} [shop]{.phrase}.
:::

</div>

</div>
:::

To configure the settings of your Mollie [Giropay]{.phrase} payment
method, follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-330591e7-0b08-25ac-bfe1-389b6299c168_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-330591e7-0b08-25ac-bfe1-389b6299c168_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to [Giropay]{.phrase} and click
    [[]{#UUID-330591e7-0b08-25ac-bfe1-389b6299c168_ui_button_configure}
    [Configure]{.guilabel} ]{.phrase}.

4.  Click [[]{#UUID-330591e7-0b08-25ac-bfe1-389b6299c168_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase} and configure your settings.

    ::: {.table .table-responsive}
    []{#idm46019175063024}
    **Table 7. Apple Pay settings**

    ::: {.table .table-responsive-contents}
    +-----------------+-----------------+-----------------------------------+
    | Setting         | Default value   | Description                       |
    +=================+=================+===================================+
    | [[]{#UUID-      | Default logo    | Upload the image to be displayed  |
    | 330591e7-0b08-2 | imported from   | as the payment method logo on     |
    | 5ac-bfe1-389b62 | Mollie          | your checkout page.               |
    | 99c168_fn_payme |                 |                                   |
    | nt_method_logo} |                 |                                   |
    | [L              |                 |                                   |
    | ogo]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-33    | ---             | Specify the payment method name   |
    | 0591e7-0b08-25a |                 | to be displayed on your checkout  |
    | c-bfe1-389b6299 |                 | page.                             |
    | c168_fn_checkou |                 |                                   |
    | t_display_name} |                 |                                   |
    | [Checkout       |                 |                                   |
    | n               |                 |                                   |
    | ame]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-3     | ---             | Specify additional information to |
    | 30591e7-0b08-25 |                 | be displayed for the payment      |
    | ac-bfe1-389b629 |                 | method on your checkout page.     |
    | 9c168_fn_checko |                 |                                   |
    | ut_description} |                 |                                   |
    | [Checkout       |                 |                                   |
    | descript        |                 |                                   |
    | ion]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-330   | Payments API    | Specify the Mollie API to be used |
    | 591e7-0b08-25ac |                 | for handling transactions in your |
    | -bfe1-389b6299c |                 | web shop:                         |
    | 168_fn_transact |                 |                                   |
    | ion_api_method} |                 | ::: itemizedlist                  |
    | [API            |                 | -   [[]                           |
    | met             |                 | (https://docs.mollie.com/referenc |
    | hod]{.guilabel} |                 | e/v2/payments-api/overview){.link |
    | ]{.phrase}      |                 |     target="_blank"}[]{#UUID-     |
    |                 |                 | 330591e7-0b08-25ac-bfe1-389b6299c |
    |                 |                 | 168_url_dev_payments_api}Payments |
    |                 |                 |     API                           |
    |                 |                 | ]{#UUID-330591e7-0b08-25ac-bfe1-3 |
    |                 |                 | 89b6299c168_url_dev_payments_api} |
    |                 |                 |                                   |
    |                 |                 | -   [                             |
    |                 |                 | [](https://docs.mollie.com/refere |
    |                 |                 | nce/v2/orders-api/overview){.link |
    |                 |                 |     target="_blank"}[]{#          |
    |                 |                 | UUID-330591e7-0b08-25ac-bfe1-389b |
    |                 |                 | 6299c168_url_dev_order_api}Orders |
    |                 |                 |                                   |
    |                 |                 | API]{#UUID-330591e7-0b08-25ac-bfe |
    |                 |                 | 1-389b6299c168_url_dev_order_api} |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                Klarna payment met |
    |                 |                 | hods only support the Orders API. |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | All countries   | Select the countries to be        |
    | 330591e7-0b08-2 | supported       | supported by the                  |
    | 5ac-bfe1-389b62 |                 | [[]{#UU                           |
    | 99c168_fn_suppo |                 | ID-330591e7-0b08-25ac-bfe1-389b62 |
    | rted_countries} |                 | 99c168_fn_transaction_api_method} |
    | [Allow payment  |                 | [API method]{.guilabel}           |
    | to specific     |                 | ]{.phrase}.                       |
    | countr          |                 |                                   |
    | ies]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | 28              | Specify the length of the order   |
    | 330591e7-0b08-2 |                 | expiry period.                    |
    | 5ac-bfe1-389b62 |                 |                                   |
    | 99c168_fn_order |                 | ::: {.note style="margin-le       |
    | _expiry_period} |                 | ft: 0.5in; margin-right: 0.5in;"} |
    | [Days to        |                 |                                   |
    | exp             |                 |  -------------------------------- |
    | ire]{.guilabel} |                 | ---- ---------------------------- |
    | ]{.phrase}      |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |        This setting is only avail |
    |                 |                 | able when you use the Orders API. |
    |                 |                 |                                   |
    |                 |                 |  -------------------------------- |
    |                 |                 | ---- ---------------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | ---             | Specify the value to be displayed |
    | 330591e7-0b08-2 |                 | in the payment details            |
    | 5ac-bfe1-389b62 |                 | description of a transaction      |
    | 99c168_fn_trans |                 | listed on the                     |
    | action_id_type} |                 | [[]{                              |
    | [Transaction    |                 | #UUID-330591e7-0b08-25ac-bfe1-389 |
    | descript        |                 | b6299c168_ui_breadcrumb_payments} |
    | ion]{.guilabel} |                 | [Transactions \>                  |
    | ]{.phrase}      |                 | Payments]{.guilabel} ]{.phrase}   |
    |                 |                 | page of your Mollie dashboard.    |
    |                 |                 | The following variables are       |
    |                 |                 | available:                        |
    |                 |                 |                                   |
    |                 |                 | ::: itemizedlist                  |
    |                 |                 | -   {orderNumber}                 |
    |                 |                 |                                   |
    |                 |                 | -   {storeName}                   |
    |                 |                 |                                   |
    |                 |                 | -   {customerFirstname}           |
    |                 |                 |                                   |
    |                 |                 | -   {customerLastname}            |
    |                 |                 |                                   |
    |                 |                 | -   {customerCompany}             |
    |                 |                 |                                   |
    |                 |                 | -   {cartNumber}.                 |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                                   |
    |                 |                 |      This setting is only availab |
    |                 |                 | le when you use the Payments API. |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-3     | ---             | Specify an alias that will be     |
    | 30591e7-0b08-25 |                 | shown in the                      |
    | ac-bfe1-389b629 |                 | [[]{                              |
    | 9c168_fn_order_ |                 | #UUID-330591e7-0b08-25ac-bfe1-389 |
    | overview_alias} |                 | b6299c168_ui_column_name_product} |
    | [Alias for      |                 | [Product]{.guilabel} ]{.phrase}   |
    | orders          |                 | column the                        |
    | overv           |                 | [[]{#                             |
    | iew]{.guilabel} |                 | UUID-330591e7-0b08-25ac-bfe1-389b |
    | ]{.phrase}      |                 | 6299c168_ui_page_orders_overview} |
    |                 |                 | [Orders]{.guilabel} ]{.phrase}    |
    |                 |                 | overview page of your             |
    |                 |                 | [Gambio]{.phrase}                 |
    |                 |                 | [dashboard]{.phrase}.             |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-33059 | 0               | Specify an additional charge for  |
    | 1e7-0b08-25ac-b |                 | a payment transaction in the      |
    | fe1-389b6299c16 |                 | default currency. If this field   |
    | 8_fn_payment_me |                 | is left empty, no surcharge will  |
    | thod_surcharge} |                 | be added.                         |
    | [Surcha         |                 |                                   |
    | rge]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID       | 0               | Specify the order in which        |
    | -330591e7-0b08- |                 | payment methods are displayed in  |
    | 25ac-bfe1-389b6 |                 | your checkout.                    |
    | 299c168_fn_disp |                 |                                   |
    | lay_sort_order} |                 | ::: itemizedlist                  |
    | [Sort order of  |                 | -   The default sort order is the |
    | display in      |                 |     order in which payment        |
    | check           |                 |     methods are displayed in your |
    | out]{.guilabel} |                 |     Mollie dashboard.             |
    | ]{.phrase}      |                 |                                   |
    |                 |                 | -   The lowest value is displayed |
    |                 |                 |     first on your checkout page.  |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    :::
    :::

    \

5.  If [Giropay]{.phrase} isn\'t already activated, activate it using
    the
    [[]{#UUID-330591e7-0b08-25ac-bfe1-389b6299c168_ui_toggle_enable_payment_method}
    [Enable payment method]{.guilabel} ]{.phrase} toggle.

6.  Click
    [[]{#UUID-330591e7-0b08-25ac-bfe1-389b6299c168_ui_button_save_settings}
    [Update]{.guilabel} ]{.phrase} to save your settings.
:::

You now offer Mollie [Giropay]{.phrase} as a payment method on the
[checkout page]{.phrase} of your [Gambio]{.phrase} [shop]{.phrase}.
:::
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
##### []{#UUID-4ec4b19b-4510-0725-c6ca-60a471ab9e3a}Enable iDEAL {#enable-ideal .title}
:::

</div>
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-8337e77f-87ca-baa0-87d9-246b0e5ba7f6}About [iDEAL]{.phrase} {#about-ideal .title}
:::

<div>

::: abstract
**Abstract**

[iDEAL]{.phrase} is the most used payment method in the Netherlands. It
lets your customers make reliable, secure and easy online payments using
direct debits to Dutch bank accounts.
:::

</div>

</div>
:::

Customers pay using the online environment of their own bank.
Transaction security is guaranteed by the bank concerned. On checking
out, customers select the [iDEAL]{.phrase} payment method, followed by
their bank. They are then forwarded to the bank\'s online environment
and asked to log in. The amount to be transferred and further payment
details will have already been filled in for them and they only need to
authorise payment. The bank then immediately confirms the payment and
customers are returned to your web shop. You can process the order
immediately because payment is guaranteed. Read more on the [Mollie
iDEAL page](){.link}.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-7f4213c8-7d36-e790-36ed-a9444fab524f}Install [iDEAL]{.phrase} {#install-ideal .title}
:::

<div>

::: abstract
**Abstract**

Install [iDEAL]{.phrase} in your [Gambio]{.phrase} [shop]{.phrase} to
offer it in your checkout.
:::

</div>

</div>
:::

Make sure you enable [iDEAL]{.phrase} in your Mollie Dashboard under
[[]{#UUID-7f4213c8-7d36-e790-36ed-a9444fab524f_ui_breadcrumb_payment_methods}
[Settings \> Website profiles \> Payment methods]{.guilabel} ]{.phrase}.

To install [iDEAL]{.phrase} in your [Gambio]{.phrase} [shop]{.phrase},
follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-7f4213c8-7d36-e790-36ed-a9444fab524f_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-7f4213c8-7d36-e790-36ed-a9444fab524f_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to [iDEAL]{.phrase}.

    If you see
    [[]{#UUID-7f4213c8-7d36-e790-36ed-a9444fab524f_ui_status_payment_method}
    [Disabled]{.guilabel} ]{.phrase} in the
    [[]{#UUID-7f4213c8-7d36-e790-36ed-a9444fab524f_ui_column_name_mollie_payment_method_status}
    [Mollie status]{.guilabel} ]{.phrase} column, enable
    [iDEAL]{.phrase} in your Mollie Dashboard before you continue.

4.  Click
    [[]{#UUID-7f4213c8-7d36-e790-36ed-a9444fab524f_ui_button_install}
    [Install]{.guilabel} ]{.phrase}.
:::

You have installed [iDEAL]{.phrase} in your [Gambio]{.phrase}
[shop]{.phrase}. It will be displayed as a payment method in your
checkout using default settings.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-8e6b33b4-3e18-c92f-8179-a4dc23758f31}Configure [iDEAL]{.phrase} {#configure-ideal .title}
:::

<div>

::: abstract
**Abstract**

Control how [iDEAL]{.phrase} looks and behaves in your [Gambio]{.phrase}
[shop]{.phrase}.
:::

</div>

</div>
:::

To configure the settings of your Mollie [iDEAL]{.phrase} payment
method, follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [shop]{.phrase} and go to
    [[]{#UUID-8e6b33b4-3e18-c92f-8179-a4dc23758f31_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center

2.  Select Mollie from the list of modules and click
    [[]{#UUID-8e6b33b4-3e18-c92f-8179-a4dc23758f31_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to [iDEAL]{.phrase} and click
    [[]{#UUID-8e6b33b4-3e18-c92f-8179-a4dc23758f31_ui_button_configure}
    [Configure]{.guilabel} ]{.phrase}.

4.  Click [[]{#UUID-8e6b33b4-3e18-c92f-8179-a4dc23758f31_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase} and configure your settings.

    ::: {.table .table-responsive}
    []{#idm46019174949584}
    **Table 8. Apple Pay settings**

    ::: {.table .table-responsive-contents}
    +-----------------+-----------------+-----------------------------------+
    | Setting         | Default value   | Description                       |
    +=================+=================+===================================+
    | [[]{#UUID-      | Default logo    | Upload the image to be displayed  |
    | 8e6b33b4-3e18-c | imported from   | as the payment method logo on     |
    | 92f-8179-a4dc23 | Mollie          | your checkout page.               |
    | 758f31_fn_payme |                 |                                   |
    | nt_method_logo} |                 |                                   |
    | [L              |                 |                                   |
    | ogo]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-8e    | ---             | Specify the payment method name   |
    | 6b33b4-3e18-c92 |                 | to be displayed on your checkout  |
    | f-8179-a4dc2375 |                 | page.                             |
    | 8f31_fn_checkou |                 |                                   |
    | t_display_name} |                 |                                   |
    | [Checkout       |                 |                                   |
    | n               |                 |                                   |
    | ame]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-8     | ---             | Specify additional information to |
    | e6b33b4-3e18-c9 |                 | be displayed for the payment      |
    | 2f-8179-a4dc237 |                 | method on your checkout page.     |
    | 58f31_fn_checko |                 |                                   |
    | ut_description} |                 |                                   |
    | [Checkout       |                 |                                   |
    | descript        |                 |                                   |
    | ion]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-8e6   | Payments API    | Specify the Mollie API to be used |
    | b33b4-3e18-c92f |                 | for handling transactions in your |
    | -8179-a4dc23758 |                 | web shop:                         |
    | f31_fn_transact |                 |                                   |
    | ion_api_method} |                 | ::: itemizedlist                  |
    | [API            |                 | -   [[]                           |
    | met             |                 | (https://docs.mollie.com/referenc |
    | hod]{.guilabel} |                 | e/v2/payments-api/overview){.link |
    | ]{.phrase}      |                 |     target="_blank"}[]{#UUID-     |
    |                 |                 | 8e6b33b4-3e18-c92f-8179-a4dc23758 |
    |                 |                 | f31_url_dev_payments_api}Payments |
    |                 |                 |     API                           |
    |                 |                 | ]{#UUID-8e6b33b4-3e18-c92f-8179-a |
    |                 |                 | 4dc23758f31_url_dev_payments_api} |
    |                 |                 |                                   |
    |                 |                 | -   [                             |
    |                 |                 | [](https://docs.mollie.com/refere |
    |                 |                 | nce/v2/orders-api/overview){.link |
    |                 |                 |     target="_blank"}[]{#          |
    |                 |                 | UUID-8e6b33b4-3e18-c92f-8179-a4dc |
    |                 |                 | 23758f31_url_dev_order_api}Orders |
    |                 |                 |                                   |
    |                 |                 | API]{#UUID-8e6b33b4-3e18-c92f-817 |
    |                 |                 | 9-a4dc23758f31_url_dev_order_api} |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                Klarna payment met |
    |                 |                 | hods only support the Orders API. |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | All countries   | Select the countries to be        |
    | 8e6b33b4-3e18-c | supported       | supported by the                  |
    | 92f-8179-a4dc23 |                 | [[]{#UU                           |
    | 758f31_fn_suppo |                 | ID-8e6b33b4-3e18-c92f-8179-a4dc23 |
    | rted_countries} |                 | 758f31_fn_transaction_api_method} |
    | [Allow payment  |                 | [API method]{.guilabel}           |
    | to specific     |                 | ]{.phrase}.                       |
    | countr          |                 |                                   |
    | ies]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | 28              | Specify the length of the order   |
    | 8e6b33b4-3e18-c |                 | expiry period.                    |
    | 92f-8179-a4dc23 |                 |                                   |
    | 758f31_fn_order |                 | ::: {.note style="margin-le       |
    | _expiry_period} |                 | ft: 0.5in; margin-right: 0.5in;"} |
    | [Days to        |                 |                                   |
    | exp             |                 |  -------------------------------- |
    | ire]{.guilabel} |                 | ---- ---------------------------- |
    | ]{.phrase}      |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |        This setting is only avail |
    |                 |                 | able when you use the Orders API. |
    |                 |                 |                                   |
    |                 |                 |  -------------------------------- |
    |                 |                 | ---- ---------------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | ---             | Specify the value to be displayed |
    | 8e6b33b4-3e18-c |                 | in the payment details            |
    | 92f-8179-a4dc23 |                 | description of a transaction      |
    | 758f31_fn_trans |                 | listed on the                     |
    | action_id_type} |                 | [[]{                              |
    | [Transaction    |                 | #UUID-8e6b33b4-3e18-c92f-8179-a4d |
    | descript        |                 | c23758f31_ui_breadcrumb_payments} |
    | ion]{.guilabel} |                 | [Transactions \>                  |
    | ]{.phrase}      |                 | Payments]{.guilabel} ]{.phrase}   |
    |                 |                 | page of your Mollie dashboard.    |
    |                 |                 | The following variables are       |
    |                 |                 | available:                        |
    |                 |                 |                                   |
    |                 |                 | ::: itemizedlist                  |
    |                 |                 | -   {orderNumber}                 |
    |                 |                 |                                   |
    |                 |                 | -   {storeName}                   |
    |                 |                 |                                   |
    |                 |                 | -   {customerFirstname}           |
    |                 |                 |                                   |
    |                 |                 | -   {customerLastname}            |
    |                 |                 |                                   |
    |                 |                 | -   {customerCompany}             |
    |                 |                 |                                   |
    |                 |                 | -   {cartNumber}.                 |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                                   |
    |                 |                 |      This setting is only availab |
    |                 |                 | le when you use the Payments API. |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-8     | ---             | Specify an alias that will be     |
    | e6b33b4-3e18-c9 |                 | shown in the                      |
    | 2f-8179-a4dc237 |                 | [[]{                              |
    | 58f31_fn_order_ |                 | #UUID-8e6b33b4-3e18-c92f-8179-a4d |
    | overview_alias} |                 | c23758f31_ui_column_name_product} |
    | [Alias for      |                 | [Product]{.guilabel} ]{.phrase}   |
    | orders          |                 | column the                        |
    | overv           |                 | [[]{#                             |
    | iew]{.guilabel} |                 | UUID-8e6b33b4-3e18-c92f-8179-a4dc |
    | ]{.phrase}      |                 | 23758f31_ui_page_orders_overview} |
    |                 |                 | [Orders]{.guilabel} ]{.phrase}    |
    |                 |                 | overview page of your             |
    |                 |                 | [Gambio]{.phrase}                 |
    |                 |                 | [dashboard]{.phrase}.             |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-8e6b3 | 0               | Specify an additional charge for  |
    | 3b4-3e18-c92f-8 |                 | a payment transaction in the      |
    | 179-a4dc23758f3 |                 | default currency. If this field   |
    | 1_fn_payment_me |                 | is left empty, no surcharge will  |
    | thod_surcharge} |                 | be added.                         |
    | [Surcha         |                 |                                   |
    | rge]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID       | 0               | Specify the order in which        |
    | -8e6b33b4-3e18- |                 | payment methods are displayed in  |
    | c92f-8179-a4dc2 |                 | your checkout.                    |
    | 3758f31_fn_disp |                 |                                   |
    | lay_sort_order} |                 | ::: itemizedlist                  |
    | [Sort order of  |                 | -   The default sort order is the |
    | display in      |                 |     order in which payment        |
    | check           |                 |     methods are displayed in your |
    | out]{.guilabel} |                 |     Mollie dashboard.             |
    | ]{.phrase}      |                 |                                   |
    |                 |                 | -   The lowest value is displayed |
    |                 |                 |     first on your checkout page.  |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    :::
    :::

    \

5.  If [iDEAL]{.phrase} isn\'t already activated, activate it using the
    [[]{#UUID-8e6b33b4-3e18-c92f-8179-a4dc23758f31_ui_toggle_enable_payment_method}
    [Enable payment method]{.guilabel} ]{.phrase} toggle.

6.  Click
    [[]{#UUID-8e6b33b4-3e18-c92f-8179-a4dc23758f31_ui_button_save_settings}
    [Update]{.guilabel} ]{.phrase} to save your settings.
:::

You now offer Mollie [iDEAL]{.phrase} as a payment method on the
[checkout page]{.phrase} of your [Gambio]{.phrase} [shop]{.phrase}.
:::
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
##### []{#UUID-1b0ad229-1328-0b28-45e5-5110f6254981}Enable the KBC/CBC Payment Button {#enable-the-kbccbc-payment-button .title}
:::

</div>
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-88e12eb1-8878-9d41-3d30-68f4a1391540}About the [KBC/CBC Payment Button]{.phrase} {#about-the-kbccbc-payment-button .title}
:::

<div>

::: abstract
**Abstract**

The [KBC/CBC Payment Button]{.phrase} is an online payment method for
customers of KBC and CBC, Belgium\'s largest consumer banks.
:::

</div>

</div>
:::

If customers choose to pay using the [KBC/CBC Payment Button]{.phrase},
they first select either KBC or CBC and are then forwarded to their own,
familiar online banking environment, where the payment details are
already filled in. They can choose between authorising the payment with
a card reader or by scanning a QR code with the KBC/CBC smartphone app.
Once authorised, payment is guaranteed. Read more on the
[[](https://www.mollie.com/en/payments/kbc-cbc){.link
target="_blank"}[]{#UUID-88e12eb1-8878-9d41-3d30-68f4a1391540_url_mollie_kbc_page}Mollie
KBC Payment
Button]{#UUID-88e12eb1-8878-9d41-3d30-68f4a1391540_url_mollie_kbc_page}.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-558ecad9-dd76-dccf-1fb9-2bd3637768b3}Install the [KBC/CBC Payment Button]{.phrase} {#install-the-kbccbc-payment-button .title}
:::

<div>

::: abstract
**Abstract**

Install the [KBC/CBC Payment Button]{.phrase} in your [Gambio]{.phrase}
[shop]{.phrase} to offer it in your checkout.
:::

</div>

</div>
:::

Make sure you enable the [KBC/CBC Payment Button]{.phrase} in your
Mollie Dashboard under
[[]{#UUID-558ecad9-dd76-dccf-1fb9-2bd3637768b3_ui_breadcrumb_payment_methods}
[Settings \> Website profiles \> Payment methods]{.guilabel} ]{.phrase}.

To install the [KBC/CBC Payment Button]{.phrase} in your
[Gambio]{.phrase} [shop]{.phrase}, follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-558ecad9-dd76-dccf-1fb9-2bd3637768b3_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-558ecad9-dd76-dccf-1fb9-2bd3637768b3_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to the [KBC/CBC Payment Button]{.phrase}.

    If you see
    [[]{#UUID-558ecad9-dd76-dccf-1fb9-2bd3637768b3_ui_status_payment_method}
    [Disabled]{.guilabel} ]{.phrase} in the
    [[]{#UUID-558ecad9-dd76-dccf-1fb9-2bd3637768b3_ui_column_name_mollie_payment_method_status}
    [Mollie status]{.guilabel} ]{.phrase} column, enable [KBC/CBC
    Payment Button]{.phrase} in your Mollie Dashboard before you
    continue.

4.  Click
    [[]{#UUID-558ecad9-dd76-dccf-1fb9-2bd3637768b3_ui_button_install}
    [Install]{.guilabel} ]{.phrase}.
:::

You have installed the [KBC/CBC Payment Button]{.phrase} in your
[Gambio]{.phrase} [shop]{.phrase}. It will be displayed as a payment
method in your checkout using default settings.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-3d405709-2872-535c-5cb6-9328727ba7b4}Configure the [KBC/CBC Payment Button]{.phrase} {#configure-the-kbccbc-payment-button .title}
:::

<div>

::: abstract
**Abstract**

Control how the [KBC/CBC Payment Button]{.phrase} looks and behaves in
your [Gambio]{.phrase} [shop]{.phrase}.
:::

</div>

</div>
:::

To configure the settings of your Mollie [KBC/CBC Payment
Button]{.phrase}, follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-3d405709-2872-535c-5cb6-9328727ba7b4_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-3d405709-2872-535c-5cb6-9328727ba7b4_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to [KBC/CBC Payment Button]{.phrase} and click
    [[]{#UUID-3d405709-2872-535c-5cb6-9328727ba7b4_ui_button_configure}
    [Configure]{.guilabel} ]{.phrase}.

4.  Click [[]{#UUID-3d405709-2872-535c-5cb6-9328727ba7b4_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase} and configure your settings.

    ::: {.table .table-responsive}
    []{#idm46019174834784}
    **Table 9. Apple Pay settings**

    ::: {.table .table-responsive-contents}
    +-----------------+-----------------+-----------------------------------+
    | Setting         | Default value   | Description                       |
    +=================+=================+===================================+
    | [[]{#UUID-      | Default logo    | Upload the image to be displayed  |
    | 3d405709-2872-5 | imported from   | as the payment method logo on     |
    | 35c-5cb6-932872 | Mollie          | your checkout page.               |
    | 7ba7b4_fn_payme |                 |                                   |
    | nt_method_logo} |                 |                                   |
    | [L              |                 |                                   |
    | ogo]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-3d    | ---             | Specify the payment method name   |
    | 405709-2872-535 |                 | to be displayed on your checkout  |
    | c-5cb6-9328727b |                 | page.                             |
    | a7b4_fn_checkou |                 |                                   |
    | t_display_name} |                 |                                   |
    | [Checkout       |                 |                                   |
    | n               |                 |                                   |
    | ame]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-3     | ---             | Specify additional information to |
    | d405709-2872-53 |                 | be displayed for the payment      |
    | 5c-5cb6-9328727 |                 | method on your checkout page.     |
    | ba7b4_fn_checko |                 |                                   |
    | ut_description} |                 |                                   |
    | [Checkout       |                 |                                   |
    | descript        |                 |                                   |
    | ion]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-3d4   | Payments API    | Specify the Mollie API to be used |
    | 05709-2872-535c |                 | for handling transactions in your |
    | -5cb6-9328727ba |                 | web shop:                         |
    | 7b4_fn_transact |                 |                                   |
    | ion_api_method} |                 | ::: itemizedlist                  |
    | [API            |                 | -   [[]                           |
    | met             |                 | (https://docs.mollie.com/referenc |
    | hod]{.guilabel} |                 | e/v2/payments-api/overview){.link |
    | ]{.phrase}      |                 |     target="_blank"}[]{#UUID-     |
    |                 |                 | 3d405709-2872-535c-5cb6-9328727ba |
    |                 |                 | 7b4_url_dev_payments_api}Payments |
    |                 |                 |     API                           |
    |                 |                 | ]{#UUID-3d405709-2872-535c-5cb6-9 |
    |                 |                 | 328727ba7b4_url_dev_payments_api} |
    |                 |                 |                                   |
    |                 |                 | -   [                             |
    |                 |                 | [](https://docs.mollie.com/refere |
    |                 |                 | nce/v2/orders-api/overview){.link |
    |                 |                 |     target="_blank"}[]{#          |
    |                 |                 | UUID-3d405709-2872-535c-5cb6-9328 |
    |                 |                 | 727ba7b4_url_dev_order_api}Orders |
    |                 |                 |                                   |
    |                 |                 | API]{#UUID-3d405709-2872-535c-5cb |
    |                 |                 | 6-9328727ba7b4_url_dev_order_api} |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                Klarna payment met |
    |                 |                 | hods only support the Orders API. |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | All countries   | Select the countries to be        |
    | 3d405709-2872-5 | supported       | supported by the                  |
    | 35c-5cb6-932872 |                 | [[]{#UU                           |
    | 7ba7b4_fn_suppo |                 | ID-3d405709-2872-535c-5cb6-932872 |
    | rted_countries} |                 | 7ba7b4_fn_transaction_api_method} |
    | [Allow payment  |                 | [API method]{.guilabel}           |
    | to specific     |                 | ]{.phrase}.                       |
    | countr          |                 |                                   |
    | ies]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | 28              | Specify the length of the order   |
    | 3d405709-2872-5 |                 | expiry period.                    |
    | 35c-5cb6-932872 |                 |                                   |
    | 7ba7b4_fn_order |                 | ::: {.note style="margin-le       |
    | _expiry_period} |                 | ft: 0.5in; margin-right: 0.5in;"} |
    | [Days to        |                 |                                   |
    | exp             |                 |  -------------------------------- |
    | ire]{.guilabel} |                 | ---- ---------------------------- |
    | ]{.phrase}      |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |        This setting is only avail |
    |                 |                 | able when you use the Orders API. |
    |                 |                 |                                   |
    |                 |                 |  -------------------------------- |
    |                 |                 | ---- ---------------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | ---             | Specify the value to be displayed |
    | 3d405709-2872-5 |                 | in the payment details            |
    | 35c-5cb6-932872 |                 | description of a transaction      |
    | 7ba7b4_fn_trans |                 | listed on the                     |
    | action_id_type} |                 | [[]{                              |
    | [Transaction    |                 | #UUID-3d405709-2872-535c-5cb6-932 |
    | descript        |                 | 8727ba7b4_ui_breadcrumb_payments} |
    | ion]{.guilabel} |                 | [Transactions \>                  |
    | ]{.phrase}      |                 | Payments]{.guilabel} ]{.phrase}   |
    |                 |                 | page of your Mollie dashboard.    |
    |                 |                 | The following variables are       |
    |                 |                 | available:                        |
    |                 |                 |                                   |
    |                 |                 | ::: itemizedlist                  |
    |                 |                 | -   {orderNumber}                 |
    |                 |                 |                                   |
    |                 |                 | -   {storeName}                   |
    |                 |                 |                                   |
    |                 |                 | -   {customerFirstname}           |
    |                 |                 |                                   |
    |                 |                 | -   {customerLastname}            |
    |                 |                 |                                   |
    |                 |                 | -   {customerCompany}             |
    |                 |                 |                                   |
    |                 |                 | -   {cartNumber}.                 |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                                   |
    |                 |                 |      This setting is only availab |
    |                 |                 | le when you use the Payments API. |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-3     | ---             | Specify an alias that will be     |
    | d405709-2872-53 |                 | shown in the                      |
    | 5c-5cb6-9328727 |                 | [[]{                              |
    | ba7b4_fn_order_ |                 | #UUID-3d405709-2872-535c-5cb6-932 |
    | overview_alias} |                 | 8727ba7b4_ui_column_name_product} |
    | [Alias for      |                 | [Product]{.guilabel} ]{.phrase}   |
    | orders          |                 | column the                        |
    | overv           |                 | [[]{#                             |
    | iew]{.guilabel} |                 | UUID-3d405709-2872-535c-5cb6-9328 |
    | ]{.phrase}      |                 | 727ba7b4_ui_page_orders_overview} |
    |                 |                 | [Orders]{.guilabel} ]{.phrase}    |
    |                 |                 | overview page of your             |
    |                 |                 | [Gambio]{.phrase}                 |
    |                 |                 | [dashboard]{.phrase}.             |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-3d405 | 0               | Specify an additional charge for  |
    | 709-2872-535c-5 |                 | a payment transaction in the      |
    | cb6-9328727ba7b |                 | default currency. If this field   |
    | 4_fn_payment_me |                 | is left empty, no surcharge will  |
    | thod_surcharge} |                 | be added.                         |
    | [Surcha         |                 |                                   |
    | rge]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID       | 0               | Specify the order in which        |
    | -3d405709-2872- |                 | payment methods are displayed in  |
    | 535c-5cb6-93287 |                 | your checkout.                    |
    | 27ba7b4_fn_disp |                 |                                   |
    | lay_sort_order} |                 | ::: itemizedlist                  |
    | [Sort order of  |                 | -   The default sort order is the |
    | display in      |                 |     order in which payment        |
    | check           |                 |     methods are displayed in your |
    | out]{.guilabel} |                 |     Mollie dashboard.             |
    | ]{.phrase}      |                 |                                   |
    |                 |                 | -   The lowest value is displayed |
    |                 |                 |     first on your checkout page.  |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    :::
    :::

    \

5.  If the [KBC/CBC Payment Button]{.phrase} isn\'t already activated,
    activate it using the
    [[]{#UUID-3d405709-2872-535c-5cb6-9328727ba7b4_ui_toggle_enable_payment_method}
    [Enable payment method]{.guilabel} ]{.phrase} toggle.

6.  Click
    [[]{#UUID-3d405709-2872-535c-5cb6-9328727ba7b4_ui_button_save_settings}
    [Update]{.guilabel} ]{.phrase} to save your settings.
:::

You now offer the Mollie [KBC/CBC Payment Button]{.phrase} as a payment
method on the [checkout page]{.phrase} of your [Gambio]{.phrase}
[shop]{.phrase}.
:::
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
##### []{#UUID-43e66a89-f0c3-f8f2-afa2-6b6083698157}Enable Klarna Pay Now {#enable-klarna-pay-now .title}
:::

</div>
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-83696fc4-b2fb-7c11-e8ee-0874ae379fea}About [Klarna Pay Now]{.phrase} {#about-klarna-pay-now .title}
:::

<div>

::: abstract
**Abstract**

With [Klarna Pay Now]{.phrase}, customers can pay for one-off
transactions securely and immediately using their own online banking
details through bank transfers or direct debit orders.
:::

</div>

</div>
:::

At checkout, customers select [Klarna Pay Now]{.phrase} and are
redirected to the Klarna portal where, after logging in, they can choose
their preferred payment method, either a bank transfer or a direct
debit. New customers are given an opportunity to create a Klarna account
during the checkout process. Read more on the
[[](https://www.mollie.com/en/payments/klarna-pay-now){.link
target="_blank"}[]{#UUID-83696fc4-b2fb-7c11-e8ee-0874ae379fea_url_klarna_pay_now_page}Mollie
Klarna Pay
Now]{#UUID-83696fc4-b2fb-7c11-e8ee-0874ae379fea_url_klarna_pay_now_page}.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-d8ee0473-0fdf-b33f-cb42-cb3de340074c}Install [Klarna Pay Now]{.phrase} {#install-klarna-pay-now .title}
:::

<div>

::: abstract
**Abstract**

Install [Klarna Pay Now]{.phrase} in your [Gambio]{.phrase}
[shop]{.phrase} to offer it in your checkout.
:::

</div>

</div>
:::

Make sure you enable [Klarna Pay Now]{.phrase} in your Mollie Dashboard
under
[[]{#UUID-d8ee0473-0fdf-b33f-cb42-cb3de340074c_ui_breadcrumb_payment_methods}
[Settings \> Website profiles \> Payment methods]{.guilabel} ]{.phrase}.

To install [Klarna Pay Now]{.phrase} in your [Gambio]{.phrase}
[shop]{.phrase}, follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-d8ee0473-0fdf-b33f-cb42-cb3de340074c_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-d8ee0473-0fdf-b33f-cb42-cb3de340074c_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to [Klarna Pay Now]{.phrase}.

    If you see
    [[]{#UUID-d8ee0473-0fdf-b33f-cb42-cb3de340074c_ui_status_payment_method}
    [Disabled]{.guilabel} ]{.phrase} in the
    [[]{#UUID-d8ee0473-0fdf-b33f-cb42-cb3de340074c_ui_column_name_mollie_payment_method_status}
    [Mollie status]{.guilabel} ]{.phrase} column, enable [Klarna Pay
    Now]{.phrase} in your Mollie Dashboard before you continue.

4.  Click
    [[]{#UUID-d8ee0473-0fdf-b33f-cb42-cb3de340074c_ui_button_install}
    [Install]{.guilabel} ]{.phrase}.
:::

You have installed [Klarna Pay Now]{.phrase} in your [Gambio]{.phrase}
[shop]{.phrase}. It will be displayed as a payment method in your
checkout using default settings.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-10e4921f-47a9-ea3c-d552-950acd0634c5}Configure [Klarna Pay Now]{.phrase} {#configure-klarna-pay-now .title}
:::

<div>

::: abstract
**Abstract**

Control how [Klarna Pay Now]{.phrase} looks and behaves in your
[Gambio]{.phrase} [shop]{.phrase}.
:::

</div>

</div>
:::

To configure the settings of your Mollie [Klarna Pay Now]{.phrase}
payment method, follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-10e4921f-47a9-ea3c-d552-950acd0634c5_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-10e4921f-47a9-ea3c-d552-950acd0634c5_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to [Klarna Pay Now]{.phrase} and click
    [[]{#UUID-10e4921f-47a9-ea3c-d552-950acd0634c5_ui_button_configure}
    [Configure]{.guilabel} ]{.phrase}.

4.  Click [[]{#UUID-10e4921f-47a9-ea3c-d552-950acd0634c5_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase} and configure your settings.

    ::: {.table .table-responsive}
    []{#idm46019174720448}
    **Table 10. Apple Pay settings**

    ::: {.table .table-responsive-contents}
    +-----------------+-----------------+-----------------------------------+
    | Setting         | Default value   | Description                       |
    +=================+=================+===================================+
    | [[]{#UUID-      | Default logo    | Upload the image to be displayed  |
    | 10e4921f-47a9-e | imported from   | as the payment method logo on     |
    | a3c-d552-950acd | Mollie          | your checkout page.               |
    | 0634c5_fn_payme |                 |                                   |
    | nt_method_logo} |                 |                                   |
    | [L              |                 |                                   |
    | ogo]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-10    | ---             | Specify the payment method name   |
    | e4921f-47a9-ea3 |                 | to be displayed on your checkout  |
    | c-d552-950acd06 |                 | page.                             |
    | 34c5_fn_checkou |                 |                                   |
    | t_display_name} |                 |                                   |
    | [Checkout       |                 |                                   |
    | n               |                 |                                   |
    | ame]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-1     | ---             | Specify additional information to |
    | 0e4921f-47a9-ea |                 | be displayed for the payment      |
    | 3c-d552-950acd0 |                 | method on your checkout page.     |
    | 634c5_fn_checko |                 |                                   |
    | ut_description} |                 |                                   |
    | [Checkout       |                 |                                   |
    | descript        |                 |                                   |
    | ion]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-10e   | Payments API    | Specify the Mollie API to be used |
    | 4921f-47a9-ea3c |                 | for handling transactions in your |
    | -d552-950acd063 |                 | web shop:                         |
    | 4c5_fn_transact |                 |                                   |
    | ion_api_method} |                 | ::: itemizedlist                  |
    | [API            |                 | -   [[]                           |
    | met             |                 | (https://docs.mollie.com/referenc |
    | hod]{.guilabel} |                 | e/v2/payments-api/overview){.link |
    | ]{.phrase}      |                 |     target="_blank"}[]{#UUID-     |
    |                 |                 | 10e4921f-47a9-ea3c-d552-950acd063 |
    |                 |                 | 4c5_url_dev_payments_api}Payments |
    |                 |                 |     API                           |
    |                 |                 | ]{#UUID-10e4921f-47a9-ea3c-d552-9 |
    |                 |                 | 50acd0634c5_url_dev_payments_api} |
    |                 |                 |                                   |
    |                 |                 | -   [                             |
    |                 |                 | [](https://docs.mollie.com/refere |
    |                 |                 | nce/v2/orders-api/overview){.link |
    |                 |                 |     target="_blank"}[]{#          |
    |                 |                 | UUID-10e4921f-47a9-ea3c-d552-950a |
    |                 |                 | cd0634c5_url_dev_order_api}Orders |
    |                 |                 |                                   |
    |                 |                 | API]{#UUID-10e4921f-47a9-ea3c-d55 |
    |                 |                 | 2-950acd0634c5_url_dev_order_api} |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                Klarna payment met |
    |                 |                 | hods only support the Orders API. |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | All countries   | Select the countries to be        |
    | 10e4921f-47a9-e | supported       | supported by the                  |
    | a3c-d552-950acd |                 | [[]{#UU                           |
    | 0634c5_fn_suppo |                 | ID-10e4921f-47a9-ea3c-d552-950acd |
    | rted_countries} |                 | 0634c5_fn_transaction_api_method} |
    | [Allow payment  |                 | [API method]{.guilabel}           |
    | to specific     |                 | ]{.phrase}.                       |
    | countr          |                 |                                   |
    | ies]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | 28              | Specify the length of the order   |
    | 10e4921f-47a9-e |                 | expiry period.                    |
    | a3c-d552-950acd |                 |                                   |
    | 0634c5_fn_order |                 | ::: {.note style="margin-le       |
    | _expiry_period} |                 | ft: 0.5in; margin-right: 0.5in;"} |
    | [Days to        |                 |                                   |
    | exp             |                 |  -------------------------------- |
    | ire]{.guilabel} |                 | ---- ---------------------------- |
    | ]{.phrase}      |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |        This setting is only avail |
    |                 |                 | able when you use the Orders API. |
    |                 |                 |                                   |
    |                 |                 |  -------------------------------- |
    |                 |                 | ---- ---------------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | ---             | Specify the value to be displayed |
    | 10e4921f-47a9-e |                 | in the payment details            |
    | a3c-d552-950acd |                 | description of a transaction      |
    | 0634c5_fn_trans |                 | listed on the                     |
    | action_id_type} |                 | [[]{                              |
    | [Transaction    |                 | #UUID-10e4921f-47a9-ea3c-d552-950 |
    | descript        |                 | acd0634c5_ui_breadcrumb_payments} |
    | ion]{.guilabel} |                 | [Transactions \>                  |
    | ]{.phrase}      |                 | Payments]{.guilabel} ]{.phrase}   |
    |                 |                 | page of your Mollie dashboard.    |
    |                 |                 | The following variables are       |
    |                 |                 | available:                        |
    |                 |                 |                                   |
    |                 |                 | ::: itemizedlist                  |
    |                 |                 | -   {orderNumber}                 |
    |                 |                 |                                   |
    |                 |                 | -   {storeName}                   |
    |                 |                 |                                   |
    |                 |                 | -   {customerFirstname}           |
    |                 |                 |                                   |
    |                 |                 | -   {customerLastname}            |
    |                 |                 |                                   |
    |                 |                 | -   {customerCompany}             |
    |                 |                 |                                   |
    |                 |                 | -   {cartNumber}.                 |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                                   |
    |                 |                 |      This setting is only availab |
    |                 |                 | le when you use the Payments API. |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-1     | ---             | Specify an alias that will be     |
    | 0e4921f-47a9-ea |                 | shown in the                      |
    | 3c-d552-950acd0 |                 | [[]{                              |
    | 634c5_fn_order_ |                 | #UUID-10e4921f-47a9-ea3c-d552-950 |
    | overview_alias} |                 | acd0634c5_ui_column_name_product} |
    | [Alias for      |                 | [Product]{.guilabel} ]{.phrase}   |
    | orders          |                 | column the                        |
    | overv           |                 | [[]{#                             |
    | iew]{.guilabel} |                 | UUID-10e4921f-47a9-ea3c-d552-950a |
    | ]{.phrase}      |                 | cd0634c5_ui_page_orders_overview} |
    |                 |                 | [Orders]{.guilabel} ]{.phrase}    |
    |                 |                 | overview page of your             |
    |                 |                 | [Gambio]{.phrase}                 |
    |                 |                 | [dashboard]{.phrase}.             |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-10e49 | 0               | Specify an additional charge for  |
    | 21f-47a9-ea3c-d |                 | a payment transaction in the      |
    | 552-950acd0634c |                 | default currency. If this field   |
    | 5_fn_payment_me |                 | is left empty, no surcharge will  |
    | thod_surcharge} |                 | be added.                         |
    | [Surcha         |                 |                                   |
    | rge]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID       | 0               | Specify the order in which        |
    | -10e4921f-47a9- |                 | payment methods are displayed in  |
    | ea3c-d552-950ac |                 | your checkout.                    |
    | d0634c5_fn_disp |                 |                                   |
    | lay_sort_order} |                 | ::: itemizedlist                  |
    | [Sort order of  |                 | -   The default sort order is the |
    | display in      |                 |     order in which payment        |
    | check           |                 |     methods are displayed in your |
    | out]{.guilabel} |                 |     Mollie dashboard.             |
    | ]{.phrase}      |                 |                                   |
    |                 |                 | -   The lowest value is displayed |
    |                 |                 |     first on your checkout page.  |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    :::
    :::

    \

5.  If [Klarna Pay Now]{.phrase} isn\'t already activated, activate it
    using the
    [[]{#UUID-10e4921f-47a9-ea3c-d552-950acd0634c5_ui_toggle_enable_payment_method}
    [Enable payment method]{.guilabel} ]{.phrase} toggle.

6.  Click
    [[]{#UUID-10e4921f-47a9-ea3c-d552-950acd0634c5_ui_button_save_settings}
    [Update]{.guilabel} ]{.phrase} to save your settings.
:::

You now offer Mollie [Klarna Pay Now]{.phrase} as a payment method on
the [checkout page]{.phrase} of your [Gambio]{.phrase} [shop]{.phrase}.
:::
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
##### []{#UUID-937dddb1-486f-4598-bf9d-c7458100b46e}Enable Klarna Pay Later {#enable-klarna-pay-later .title}
:::

</div>
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-e3af2820-a4c4-b319-55ba-4c564b22bac9}About [Klarna Pay Later]{.phrase} {#about-klarna-pay-later .title}
:::

<div>

::: abstract
**Abstract**

[Klarna Pay Later]{.phrase} is available for customers residing in The
Netherlands, Austria, Germany, Belgium and Finland. After you\'ve
shipped the goods, your customers need to settle their invoice within a
fixed number of days, which varies depending on their location.
:::

</div>

</div>
:::

On checking out, customers select [Klarna Pay Later]{.phrase} as their
payment method. Customers using Klarna for the first time fill out their
email address and date of birth. Returning customers may also be asked
to fill out their phone number and date of birth. After submitting an
order, customers receive an email with a payment link. Clicking the link
brings them to the Klarna consumer portal where they pay with their
preferred payment method. Read more on the
[[](https://www.mollie.com/en/payments/klarna-pay-later){.link
target="_blank"}[]{#UUID-e3af2820-a4c4-b319-55ba-4c564b22bac9_url_klarna_pay_later_page}Mollie
Klarna Pay
Later]{#UUID-e3af2820-a4c4-b319-55ba-4c564b22bac9_url_klarna_pay_later_page}.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-9115656a-e359-7f4a-6448-db6f7fed0963}Install [Klarna Pay Later]{.phrase} {#install-klarna-pay-later .title}
:::

<div>

::: abstract
**Abstract**

Install [Klarna Pay Later]{.phrase} in your [Gambio]{.phrase}
[shop]{.phrase} to offer it in your checkout.
:::

</div>

</div>
:::

Make sure you enable [Klarna Pay Later]{.phrase} in your Mollie
Dashboard under
[[]{#UUID-9115656a-e359-7f4a-6448-db6f7fed0963_ui_breadcrumb_payment_methods}
[Settings \> Website profiles \> Payment methods]{.guilabel} ]{.phrase}.

To install [Klarna Pay Later]{.phrase} in your [Gambio]{.phrase}
[shop]{.phrase}, follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-9115656a-e359-7f4a-6448-db6f7fed0963_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-9115656a-e359-7f4a-6448-db6f7fed0963_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to [Klarna Pay Later]{.phrase}.

    If you see
    [[]{#UUID-9115656a-e359-7f4a-6448-db6f7fed0963_ui_status_payment_method}
    [Disabled]{.guilabel} ]{.phrase} in the
    [[]{#UUID-9115656a-e359-7f4a-6448-db6f7fed0963_ui_column_name_mollie_payment_method_status}
    [Mollie status]{.guilabel} ]{.phrase} column, enable [Klarna Pay
    Later]{.phrase} in your Mollie Dashboard before you continue.

4.  Click
    [[]{#UUID-9115656a-e359-7f4a-6448-db6f7fed0963_ui_button_install}
    [Install]{.guilabel} ]{.phrase}.
:::

You have installed [Klarna Pay Later]{.phrase} in your [Gambio]{.phrase}
[shop]{.phrase}. It will be displayed as a payment method in your
checkout using default settings.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-7fd6b112-3729-9b29-65e2-d5b372c20d25}Configure [Klarna Pay Later]{.phrase} {#configure-klarna-pay-later .title}
:::

<div>

::: abstract
**Abstract**

Control how [Klarna Pay Later]{.phrase} looks and behaves in your
[Gambio]{.phrase} [shop]{.phrase}.
:::

</div>

</div>
:::

To configure the settings of your Mollie [Klarna Pay Later]{.phrase}
payment method, follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-7fd6b112-3729-9b29-65e2-d5b372c20d25_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-7fd6b112-3729-9b29-65e2-d5b372c20d25_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to [Klarna Pay Later]{.phrase} and click
    [[]{#UUID-7fd6b112-3729-9b29-65e2-d5b372c20d25_ui_button_configure}
    [Configure]{.guilabel} ]{.phrase}.

4.  Click [[]{#UUID-7fd6b112-3729-9b29-65e2-d5b372c20d25_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase} and configure your settings.

    ::: {.table .table-responsive}
    []{#idm46019174541168}
    **Table 11. Apple Pay settings**

    ::: {.table .table-responsive-contents}
    +-----------------+-----------------+-----------------------------------+
    | Setting         | Default value   | Description                       |
    +=================+=================+===================================+
    | [[]{#UUID-      | Default logo    | Upload the image to be displayed  |
    | 7fd6b112-3729-9 | imported from   | as the payment method logo on     |
    | b29-65e2-d5b372 | Mollie          | your checkout page.               |
    | c20d25_fn_payme |                 |                                   |
    | nt_method_logo} |                 |                                   |
    | [L              |                 |                                   |
    | ogo]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-7f    | ---             | Specify the payment method name   |
    | d6b112-3729-9b2 |                 | to be displayed on your checkout  |
    | 9-65e2-d5b372c2 |                 | page.                             |
    | 0d25_fn_checkou |                 |                                   |
    | t_display_name} |                 |                                   |
    | [Checkout       |                 |                                   |
    | n               |                 |                                   |
    | ame]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-7     | ---             | Specify additional information to |
    | fd6b112-3729-9b |                 | be displayed for the payment      |
    | 29-65e2-d5b372c |                 | method on your checkout page.     |
    | 20d25_fn_checko |                 |                                   |
    | ut_description} |                 |                                   |
    | [Checkout       |                 |                                   |
    | descript        |                 |                                   |
    | ion]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-7fd   | Payments API    | Specify the Mollie API to be used |
    | 6b112-3729-9b29 |                 | for handling transactions in your |
    | -65e2-d5b372c20 |                 | web shop:                         |
    | d25_fn_transact |                 |                                   |
    | ion_api_method} |                 | ::: itemizedlist                  |
    | [API            |                 | -   [[]                           |
    | met             |                 | (https://docs.mollie.com/referenc |
    | hod]{.guilabel} |                 | e/v2/payments-api/overview){.link |
    | ]{.phrase}      |                 |     target="_blank"}[]{#UUID-     |
    |                 |                 | 7fd6b112-3729-9b29-65e2-d5b372c20 |
    |                 |                 | d25_url_dev_payments_api}Payments |
    |                 |                 |     API                           |
    |                 |                 | ]{#UUID-7fd6b112-3729-9b29-65e2-d |
    |                 |                 | 5b372c20d25_url_dev_payments_api} |
    |                 |                 |                                   |
    |                 |                 | -   [                             |
    |                 |                 | [](https://docs.mollie.com/refere |
    |                 |                 | nce/v2/orders-api/overview){.link |
    |                 |                 |     target="_blank"}[]{#          |
    |                 |                 | UUID-7fd6b112-3729-9b29-65e2-d5b3 |
    |                 |                 | 72c20d25_url_dev_order_api}Orders |
    |                 |                 |                                   |
    |                 |                 | API]{#UUID-7fd6b112-3729-9b29-65e |
    |                 |                 | 2-d5b372c20d25_url_dev_order_api} |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                Klarna payment met |
    |                 |                 | hods only support the Orders API. |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | All countries   | Select the countries to be        |
    | 7fd6b112-3729-9 | supported       | supported by the                  |
    | b29-65e2-d5b372 |                 | [[]{#UU                           |
    | c20d25_fn_suppo |                 | ID-7fd6b112-3729-9b29-65e2-d5b372 |
    | rted_countries} |                 | c20d25_fn_transaction_api_method} |
    | [Allow payment  |                 | [API method]{.guilabel}           |
    | to specific     |                 | ]{.phrase}.                       |
    | countr          |                 |                                   |
    | ies]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | 28              | Specify the length of the order   |
    | 7fd6b112-3729-9 |                 | expiry period.                    |
    | b29-65e2-d5b372 |                 |                                   |
    | c20d25_fn_order |                 | ::: {.note style="margin-le       |
    | _expiry_period} |                 | ft: 0.5in; margin-right: 0.5in;"} |
    | [Days to        |                 |                                   |
    | exp             |                 |  -------------------------------- |
    | ire]{.guilabel} |                 | ---- ---------------------------- |
    | ]{.phrase}      |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |        This setting is only avail |
    |                 |                 | able when you use the Orders API. |
    |                 |                 |                                   |
    |                 |                 |  -------------------------------- |
    |                 |                 | ---- ---------------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | ---             | Specify the value to be displayed |
    | 7fd6b112-3729-9 |                 | in the payment details            |
    | b29-65e2-d5b372 |                 | description of a transaction      |
    | c20d25_fn_trans |                 | listed on the                     |
    | action_id_type} |                 | [[]{                              |
    | [Transaction    |                 | #UUID-7fd6b112-3729-9b29-65e2-d5b |
    | descript        |                 | 372c20d25_ui_breadcrumb_payments} |
    | ion]{.guilabel} |                 | [Transactions \>                  |
    | ]{.phrase}      |                 | Payments]{.guilabel} ]{.phrase}   |
    |                 |                 | page of your Mollie dashboard.    |
    |                 |                 | The following variables are       |
    |                 |                 | available:                        |
    |                 |                 |                                   |
    |                 |                 | ::: itemizedlist                  |
    |                 |                 | -   {orderNumber}                 |
    |                 |                 |                                   |
    |                 |                 | -   {storeName}                   |
    |                 |                 |                                   |
    |                 |                 | -   {customerFirstname}           |
    |                 |                 |                                   |
    |                 |                 | -   {customerLastname}            |
    |                 |                 |                                   |
    |                 |                 | -   {customerCompany}             |
    |                 |                 |                                   |
    |                 |                 | -   {cartNumber}.                 |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                                   |
    |                 |                 |      This setting is only availab |
    |                 |                 | le when you use the Payments API. |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-7     | ---             | Specify an alias that will be     |
    | fd6b112-3729-9b |                 | shown in the                      |
    | 29-65e2-d5b372c |                 | [[]{                              |
    | 20d25_fn_order_ |                 | #UUID-7fd6b112-3729-9b29-65e2-d5b |
    | overview_alias} |                 | 372c20d25_ui_column_name_product} |
    | [Alias for      |                 | [Product]{.guilabel} ]{.phrase}   |
    | orders          |                 | column the                        |
    | overv           |                 | [[]{#                             |
    | iew]{.guilabel} |                 | UUID-7fd6b112-3729-9b29-65e2-d5b3 |
    | ]{.phrase}      |                 | 72c20d25_ui_page_orders_overview} |
    |                 |                 | [Orders]{.guilabel} ]{.phrase}    |
    |                 |                 | overview page of your             |
    |                 |                 | [Gambio]{.phrase}                 |
    |                 |                 | [dashboard]{.phrase}.             |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-7fd6b | 0               | Specify an additional charge for  |
    | 112-3729-9b29-6 |                 | a payment transaction in the      |
    | 5e2-d5b372c20d2 |                 | default currency. If this field   |
    | 5_fn_payment_me |                 | is left empty, no surcharge will  |
    | thod_surcharge} |                 | be added.                         |
    | [Surcha         |                 |                                   |
    | rge]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID       | 0               | Specify the order in which        |
    | -7fd6b112-3729- |                 | payment methods are displayed in  |
    | 9b29-65e2-d5b37 |                 | your checkout.                    |
    | 2c20d25_fn_disp |                 |                                   |
    | lay_sort_order} |                 | ::: itemizedlist                  |
    | [Sort order of  |                 | -   The default sort order is the |
    | display in      |                 |     order in which payment        |
    | check           |                 |     methods are displayed in your |
    | out]{.guilabel} |                 |     Mollie dashboard.             |
    | ]{.phrase}      |                 |                                   |
    |                 |                 | -   The lowest value is displayed |
    |                 |                 |     first on your checkout page.  |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    :::
    :::

    \

5.  If [Klarna Pay Later]{.phrase} isn\'t already activated, activate it
    using the
    [[]{#UUID-7fd6b112-3729-9b29-65e2-d5b372c20d25_ui_toggle_enable_payment_method}
    [Enable payment method]{.guilabel} ]{.phrase} toggle.

6.  Click
    [[]{#UUID-7fd6b112-3729-9b29-65e2-d5b372c20d25_ui_button_save_settings}
    [Update]{.guilabel} ]{.phrase} to save your settings.
:::

You now offer Mollie [Klarna Pay Later]{.phrase} as a payment method on
the [checkout page]{.phrase} of your [Gambio]{.phrase} [shop]{.phrase}.
:::
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
##### []{#UUID-6eca19cb-5277-6950-b421-97b99ee5df13}Enable Klarna Slice It {#enable-klarna-slice-it .title}
:::

</div>
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-125584fc-f50c-31f2-72ae-e354aef10b77}About [Klarna Slice It]{.phrase} {#about-klarna-slice-it .title}
:::

<div>

::: abstract
**Abstract**

With [Klarna Slice It]{.phrase} you can offer your customers financing,
without them having to go through a lengthy sign up process.
:::

</div>

</div>
:::

Klarna does the affordability check for you when a customer signs up for
[Klarna Slice It]{.phrase}. On checking out, a signed up customer simply
selects \'Slice it\' as the payment method, after which they pay by
simply filling out their email address or phone number and date of
birth. Customers who are new to [Klarna Slice It]{.phrase} are given an
opportunity to sign up during the checkout process. After submitting
orders, customer receive an email with a payment link, and the order
amount is added to the total balance of their Klarna account. Customers
can pay with their preferred payment method through the Klarna consumer
portal, or in the Klarna app. Read more on the
[[](https://www.mollie.com/en/payments/klarna-slice-it){.link
target="_blank"}[]{#UUID-125584fc-f50c-31f2-72ae-e354aef10b77_url_klarna_slice_it_page}Mollie
Klarna Slice
It]{#UUID-125584fc-f50c-31f2-72ae-e354aef10b77_url_klarna_slice_it_page}.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-c34faa39-280f-c72a-698e-19e10a53966e}Install [Klarna Slice It]{.phrase} {#install-klarna-slice-it .title}
:::

<div>

::: abstract
**Abstract**

Install [Klarna Slice It]{.phrase} in your [Gambio]{.phrase}
[shop]{.phrase} to offer it in your checkout.
:::

</div>

</div>
:::

Make sure you enable [Klarna Slice It]{.phrase} in your Mollie Dashboard
under
[[]{#UUID-c34faa39-280f-c72a-698e-19e10a53966e_ui_breadcrumb_payment_methods}
[Settings \> Website profiles \> Payment methods]{.guilabel} ]{.phrase}.

To install [Klarna Slice It]{.phrase} in your [Gambio]{.phrase}
[shop]{.phrase}, follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-c34faa39-280f-c72a-698e-19e10a53966e_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-c34faa39-280f-c72a-698e-19e10a53966e_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to [Klarna Slice It]{.phrase}.

    If you see
    [[]{#UUID-c34faa39-280f-c72a-698e-19e10a53966e_ui_status_payment_method}
    [Disabled]{.guilabel} ]{.phrase} in the
    [[]{#UUID-c34faa39-280f-c72a-698e-19e10a53966e_ui_column_name_mollie_payment_method_status}
    [Mollie status]{.guilabel} ]{.phrase} column, enable [Klarna Slice
    It]{.phrase} in your Mollie Dashboard before you continue.

4.  Click
    [[]{#UUID-c34faa39-280f-c72a-698e-19e10a53966e_ui_button_install}
    [Install]{.guilabel} ]{.phrase}.
:::

You have installed [Klarna Slice It]{.phrase} in your [Gambio]{.phrase}
[shop]{.phrase}. It will be displayed as a payment method in your
checkout using default settings.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-43f55aba-aeef-b3e8-2a0a-fadba8a5b8af}Configure [Klarna Slice It]{.phrase} {#configure-klarna-slice-it .title}
:::

<div>

::: abstract
**Abstract**

Control how [Klarna Slice It]{.phrase} looks and behaves in your
[Gambio]{.phrase} [shop]{.phrase}.
:::

</div>

</div>
:::

To configure the settings of your Mollie [Klarna Slice It]{.phrase}
payment method, follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-43f55aba-aeef-b3e8-2a0a-fadba8a5b8af_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-43f55aba-aeef-b3e8-2a0a-fadba8a5b8af_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to [Klarna Slice It]{.phrase} and click
    [[]{#UUID-43f55aba-aeef-b3e8-2a0a-fadba8a5b8af_ui_button_configure}
    [Configure]{.guilabel} ]{.phrase}.

4.  Click [[]{#UUID-43f55aba-aeef-b3e8-2a0a-fadba8a5b8af_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase} and configure your settings.

    ::: {.table .table-responsive}
    []{#idm46019174426560}
    **Table 12. Apple Pay settings**

    ::: {.table .table-responsive-contents}
    +-----------------+-----------------+-----------------------------------+
    | Setting         | Default value   | Description                       |
    +=================+=================+===================================+
    | [[]{#UUID-      | Default logo    | Upload the image to be displayed  |
    | 43f55aba-aeef-b | imported from   | as the payment method logo on     |
    | 3e8-2a0a-fadba8 | Mollie          | your checkout page.               |
    | a5b8af_fn_payme |                 |                                   |
    | nt_method_logo} |                 |                                   |
    | [L              |                 |                                   |
    | ogo]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-43    | ---             | Specify the payment method name   |
    | f55aba-aeef-b3e |                 | to be displayed on your checkout  |
    | 8-2a0a-fadba8a5 |                 | page.                             |
    | b8af_fn_checkou |                 |                                   |
    | t_display_name} |                 |                                   |
    | [Checkout       |                 |                                   |
    | n               |                 |                                   |
    | ame]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-4     | ---             | Specify additional information to |
    | 3f55aba-aeef-b3 |                 | be displayed for the payment      |
    | e8-2a0a-fadba8a |                 | method on your checkout page.     |
    | 5b8af_fn_checko |                 |                                   |
    | ut_description} |                 |                                   |
    | [Checkout       |                 |                                   |
    | descript        |                 |                                   |
    | ion]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-43f   | Payments API    | Specify the Mollie API to be used |
    | 55aba-aeef-b3e8 |                 | for handling transactions in your |
    | -2a0a-fadba8a5b |                 | web shop:                         |
    | 8af_fn_transact |                 |                                   |
    | ion_api_method} |                 | ::: itemizedlist                  |
    | [API            |                 | -   [[]                           |
    | met             |                 | (https://docs.mollie.com/referenc |
    | hod]{.guilabel} |                 | e/v2/payments-api/overview){.link |
    | ]{.phrase}      |                 |     target="_blank"}[]{#UUID-     |
    |                 |                 | 43f55aba-aeef-b3e8-2a0a-fadba8a5b |
    |                 |                 | 8af_url_dev_payments_api}Payments |
    |                 |                 |     API                           |
    |                 |                 | ]{#UUID-43f55aba-aeef-b3e8-2a0a-f |
    |                 |                 | adba8a5b8af_url_dev_payments_api} |
    |                 |                 |                                   |
    |                 |                 | -   [                             |
    |                 |                 | [](https://docs.mollie.com/refere |
    |                 |                 | nce/v2/orders-api/overview){.link |
    |                 |                 |     target="_blank"}[]{#          |
    |                 |                 | UUID-43f55aba-aeef-b3e8-2a0a-fadb |
    |                 |                 | a8a5b8af_url_dev_order_api}Orders |
    |                 |                 |                                   |
    |                 |                 | API]{#UUID-43f55aba-aeef-b3e8-2a0 |
    |                 |                 | a-fadba8a5b8af_url_dev_order_api} |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                Klarna payment met |
    |                 |                 | hods only support the Orders API. |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | All countries   | Select the countries to be        |
    | 43f55aba-aeef-b | supported       | supported by the                  |
    | 3e8-2a0a-fadba8 |                 | [[]{#UU                           |
    | a5b8af_fn_suppo |                 | ID-43f55aba-aeef-b3e8-2a0a-fadba8 |
    | rted_countries} |                 | a5b8af_fn_transaction_api_method} |
    | [Allow payment  |                 | [API method]{.guilabel}           |
    | to specific     |                 | ]{.phrase}.                       |
    | countr          |                 |                                   |
    | ies]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | 28              | Specify the length of the order   |
    | 43f55aba-aeef-b |                 | expiry period.                    |
    | 3e8-2a0a-fadba8 |                 |                                   |
    | a5b8af_fn_order |                 | ::: {.note style="margin-le       |
    | _expiry_period} |                 | ft: 0.5in; margin-right: 0.5in;"} |
    | [Days to        |                 |                                   |
    | exp             |                 |  -------------------------------- |
    | ire]{.guilabel} |                 | ---- ---------------------------- |
    | ]{.phrase}      |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |        This setting is only avail |
    |                 |                 | able when you use the Orders API. |
    |                 |                 |                                   |
    |                 |                 |  -------------------------------- |
    |                 |                 | ---- ---------------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | ---             | Specify the value to be displayed |
    | 43f55aba-aeef-b |                 | in the payment details            |
    | 3e8-2a0a-fadba8 |                 | description of a transaction      |
    | a5b8af_fn_trans |                 | listed on the                     |
    | action_id_type} |                 | [[]{                              |
    | [Transaction    |                 | #UUID-43f55aba-aeef-b3e8-2a0a-fad |
    | descript        |                 | ba8a5b8af_ui_breadcrumb_payments} |
    | ion]{.guilabel} |                 | [Transactions \>                  |
    | ]{.phrase}      |                 | Payments]{.guilabel} ]{.phrase}   |
    |                 |                 | page of your Mollie dashboard.    |
    |                 |                 | The following variables are       |
    |                 |                 | available:                        |
    |                 |                 |                                   |
    |                 |                 | ::: itemizedlist                  |
    |                 |                 | -   {orderNumber}                 |
    |                 |                 |                                   |
    |                 |                 | -   {storeName}                   |
    |                 |                 |                                   |
    |                 |                 | -   {customerFirstname}           |
    |                 |                 |                                   |
    |                 |                 | -   {customerLastname}            |
    |                 |                 |                                   |
    |                 |                 | -   {customerCompany}             |
    |                 |                 |                                   |
    |                 |                 | -   {cartNumber}.                 |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                                   |
    |                 |                 |      This setting is only availab |
    |                 |                 | le when you use the Payments API. |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-4     | ---             | Specify an alias that will be     |
    | 3f55aba-aeef-b3 |                 | shown in the                      |
    | e8-2a0a-fadba8a |                 | [[]{                              |
    | 5b8af_fn_order_ |                 | #UUID-43f55aba-aeef-b3e8-2a0a-fad |
    | overview_alias} |                 | ba8a5b8af_ui_column_name_product} |
    | [Alias for      |                 | [Product]{.guilabel} ]{.phrase}   |
    | orders          |                 | column the                        |
    | overv           |                 | [[]{#                             |
    | iew]{.guilabel} |                 | UUID-43f55aba-aeef-b3e8-2a0a-fadb |
    | ]{.phrase}      |                 | a8a5b8af_ui_page_orders_overview} |
    |                 |                 | [Orders]{.guilabel} ]{.phrase}    |
    |                 |                 | overview page of your             |
    |                 |                 | [Gambio]{.phrase}                 |
    |                 |                 | [dashboard]{.phrase}.             |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-43f55 | 0               | Specify an additional charge for  |
    | aba-aeef-b3e8-2 |                 | a payment transaction in the      |
    | a0a-fadba8a5b8a |                 | default currency. If this field   |
    | f_fn_payment_me |                 | is left empty, no surcharge will  |
    | thod_surcharge} |                 | be added.                         |
    | [Surcha         |                 |                                   |
    | rge]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID       | 0               | Specify the order in which        |
    | -43f55aba-aeef- |                 | payment methods are displayed in  |
    | b3e8-2a0a-fadba |                 | your checkout.                    |
    | 8a5b8af_fn_disp |                 |                                   |
    | lay_sort_order} |                 | ::: itemizedlist                  |
    | [Sort order of  |                 | -   The default sort order is the |
    | display in      |                 |     order in which payment        |
    | check           |                 |     methods are displayed in your |
    | out]{.guilabel} |                 |     Mollie dashboard.             |
    | ]{.phrase}      |                 |                                   |
    |                 |                 | -   The lowest value is displayed |
    |                 |                 |     first on your checkout page.  |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    :::
    :::

    \

5.  If [Klarna Slice It]{.phrase} isn\'t already activated, activate it
    using the
    [[]{#UUID-43f55aba-aeef-b3e8-2a0a-fadba8a5b8af_ui_toggle_enable_payment_method}
    [Enable payment method]{.guilabel} ]{.phrase} toggle.

6.  Click
    [[]{#UUID-43f55aba-aeef-b3e8-2a0a-fadba8a5b8af_ui_button_save_settings}
    [Update]{.guilabel} ]{.phrase} to save your settings.
:::

You now offer Mollie [Klarna Slice It]{.phrase} as a payment method on
the [checkout page]{.phrase} of your [Gambio]{.phrase} [shop]{.phrase}.
:::
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
##### []{#UUID-e6290962-9794-4058-48bb-100c72e0fcad}Enable Paypal {#enable-paypal .title}
:::

</div>
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-86ef74dc-a8c6-8939-bbae-d249a1f4e0bd}About [PayPal]{.phrase} {#about-paypal .title}
:::

<div>

::: abstract
**Abstract**

[PayPal]{.phrase} is the most used online wallet in the world, with over
184 million active users. It can be used as a payment method in more
than 200 countries.
:::

</div>

</div>
:::

A [PayPal]{.phrase} business account is required to receive payments
through [PayPal]{.phrase}. This account can then be easily connected to
a Mollie account. When customers choose [PayPal]{.phrase} as their
payment method online, they\'re forwarded to the [PayPal]{.phrase}
payment page, where they log in to their [PayPal]{.phrase} account.
Here, they choose one of the payment options linked to their
[PayPal]{.phrase} account and authorise the payment. Merchants receive
instant feedback from Mollie when the status of the payment is known.
The amount will be added directly to your [PayPal]{.phrase} account.
From there, you can transfer it to your bank account. Read more on the
[[](https://www.mollie.com/en/payments/paypal){.link
target="_blank"}[]{#UUID-86ef74dc-a8c6-8939-bbae-d249a1f4e0bd_url_klarna_paypal_page}Mollie
PayPal]{#UUID-86ef74dc-a8c6-8939-bbae-d249a1f4e0bd_url_klarna_paypal_page}.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-5030137e-0070-b272-2e41-ff01b58bf2cc}Install [PayPal]{.phrase} {#install-paypal .title}
:::

<div>

::: abstract
**Abstract**

Install [PayPal]{.phrase} in your [Gambio]{.phrase} [shop]{.phrase} to
offer it in your checkout.
:::

</div>

</div>
:::

Make sure you enable [PayPal]{.phrase} in your Mollie Dashboard under
[[]{#UUID-5030137e-0070-b272-2e41-ff01b58bf2cc_ui_breadcrumb_payment_methods}
[Settings \> Website profiles \> Payment methods]{.guilabel} ]{.phrase}.

To install [PayPal]{.phrase} in your [Gambio]{.phrase} [shop]{.phrase},
follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-5030137e-0070-b272-2e41-ff01b58bf2cc_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-5030137e-0070-b272-2e41-ff01b58bf2cc_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to [PayPal]{.phrase}.

    If you see
    [[]{#UUID-5030137e-0070-b272-2e41-ff01b58bf2cc_ui_status_payment_method}
    [Disabled]{.guilabel} ]{.phrase} in the
    [[]{#UUID-5030137e-0070-b272-2e41-ff01b58bf2cc_ui_column_name_mollie_payment_method_status}
    [Mollie status]{.guilabel} ]{.phrase} column, enable
    [PayPal]{.phrase} in your Mollie Dashboard before you continue.

4.  Click
    [[]{#UUID-5030137e-0070-b272-2e41-ff01b58bf2cc_ui_button_install}
    [Install]{.guilabel} ]{.phrase}.
:::

You have installed [PayPal]{.phrase} in your [Gambio]{.phrase}
[shop]{.phrase}. It will be displayed as a payment method in your
checkout using default settings.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-a7852699-80a3-025f-4543-c3a2577347d4}Configure [PayPal]{.phrase} {#configure-paypal .title}
:::

<div>

::: abstract
**Abstract**

Control how [PayPal]{.phrase} looks and behaves in your
[Gambio]{.phrase} [shop]{.phrase}.
:::

</div>

</div>
:::

To configure the settings of your Mollie [PayPal]{.phrase} payment
method, follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-a7852699-80a3-025f-4543-c3a2577347d4_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-a7852699-80a3-025f-4543-c3a2577347d4_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to [PayPal]{.phrase} and click
    [[]{#UUID-a7852699-80a3-025f-4543-c3a2577347d4_ui_button_configure}
    [Configure]{.guilabel} ]{.phrase}.

4.  Click [[]{#UUID-a7852699-80a3-025f-4543-c3a2577347d4_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase} and configure your settings.

    ::: {.table .table-responsive}
    []{#idm46019174307696}
    **Table 13. Apple Pay settings**

    ::: {.table .table-responsive-contents}
    +-----------------+-----------------+-----------------------------------+
    | Setting         | Default value   | Description                       |
    +=================+=================+===================================+
    | [[]{#UUID-      | Default logo    | Upload the image to be displayed  |
    | a7852699-80a3-0 | imported from   | as the payment method logo on     |
    | 25f-4543-c3a257 | Mollie          | your checkout page.               |
    | 7347d4_fn_payme |                 |                                   |
    | nt_method_logo} |                 |                                   |
    | [L              |                 |                                   |
    | ogo]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-a7    | ---             | Specify the payment method name   |
    | 852699-80a3-025 |                 | to be displayed on your checkout  |
    | f-4543-c3a25773 |                 | page.                             |
    | 47d4_fn_checkou |                 |                                   |
    | t_display_name} |                 |                                   |
    | [Checkout       |                 |                                   |
    | n               |                 |                                   |
    | ame]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-a     | ---             | Specify additional information to |
    | 7852699-80a3-02 |                 | be displayed for the payment      |
    | 5f-4543-c3a2577 |                 | method on your checkout page.     |
    | 347d4_fn_checko |                 |                                   |
    | ut_description} |                 |                                   |
    | [Checkout       |                 |                                   |
    | descript        |                 |                                   |
    | ion]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-a78   | Payments API    | Specify the Mollie API to be used |
    | 52699-80a3-025f |                 | for handling transactions in your |
    | -4543-c3a257734 |                 | web shop:                         |
    | 7d4_fn_transact |                 |                                   |
    | ion_api_method} |                 | ::: itemizedlist                  |
    | [API            |                 | -   [[]                           |
    | met             |                 | (https://docs.mollie.com/referenc |
    | hod]{.guilabel} |                 | e/v2/payments-api/overview){.link |
    | ]{.phrase}      |                 |     target="_blank"}[]{#UUID-     |
    |                 |                 | a7852699-80a3-025f-4543-c3a257734 |
    |                 |                 | 7d4_url_dev_payments_api}Payments |
    |                 |                 |     API                           |
    |                 |                 | ]{#UUID-a7852699-80a3-025f-4543-c |
    |                 |                 | 3a2577347d4_url_dev_payments_api} |
    |                 |                 |                                   |
    |                 |                 | -   [                             |
    |                 |                 | [](https://docs.mollie.com/refere |
    |                 |                 | nce/v2/orders-api/overview){.link |
    |                 |                 |     target="_blank"}[]{#          |
    |                 |                 | UUID-a7852699-80a3-025f-4543-c3a2 |
    |                 |                 | 577347d4_url_dev_order_api}Orders |
    |                 |                 |                                   |
    |                 |                 | API]{#UUID-a7852699-80a3-025f-454 |
    |                 |                 | 3-c3a2577347d4_url_dev_order_api} |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                Klarna payment met |
    |                 |                 | hods only support the Orders API. |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | All countries   | Select the countries to be        |
    | a7852699-80a3-0 | supported       | supported by the                  |
    | 25f-4543-c3a257 |                 | [[]{#UU                           |
    | 7347d4_fn_suppo |                 | ID-a7852699-80a3-025f-4543-c3a257 |
    | rted_countries} |                 | 7347d4_fn_transaction_api_method} |
    | [Allow payment  |                 | [API method]{.guilabel}           |
    | to specific     |                 | ]{.phrase}.                       |
    | countr          |                 |                                   |
    | ies]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | 28              | Specify the length of the order   |
    | a7852699-80a3-0 |                 | expiry period.                    |
    | 25f-4543-c3a257 |                 |                                   |
    | 7347d4_fn_order |                 | ::: {.note style="margin-le       |
    | _expiry_period} |                 | ft: 0.5in; margin-right: 0.5in;"} |
    | [Days to        |                 |                                   |
    | exp             |                 |  -------------------------------- |
    | ire]{.guilabel} |                 | ---- ---------------------------- |
    | ]{.phrase}      |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |        This setting is only avail |
    |                 |                 | able when you use the Orders API. |
    |                 |                 |                                   |
    |                 |                 |  -------------------------------- |
    |                 |                 | ---- ---------------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | ---             | Specify the value to be displayed |
    | a7852699-80a3-0 |                 | in the payment details            |
    | 25f-4543-c3a257 |                 | description of a transaction      |
    | 7347d4_fn_trans |                 | listed on the                     |
    | action_id_type} |                 | [[]{                              |
    | [Transaction    |                 | #UUID-a7852699-80a3-025f-4543-c3a |
    | descript        |                 | 2577347d4_ui_breadcrumb_payments} |
    | ion]{.guilabel} |                 | [Transactions \>                  |
    | ]{.phrase}      |                 | Payments]{.guilabel} ]{.phrase}   |
    |                 |                 | page of your Mollie dashboard.    |
    |                 |                 | The following variables are       |
    |                 |                 | available:                        |
    |                 |                 |                                   |
    |                 |                 | ::: itemizedlist                  |
    |                 |                 | -   {orderNumber}                 |
    |                 |                 |                                   |
    |                 |                 | -   {storeName}                   |
    |                 |                 |                                   |
    |                 |                 | -   {customerFirstname}           |
    |                 |                 |                                   |
    |                 |                 | -   {customerLastname}            |
    |                 |                 |                                   |
    |                 |                 | -   {customerCompany}             |
    |                 |                 |                                   |
    |                 |                 | -   {cartNumber}.                 |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                                   |
    |                 |                 |      This setting is only availab |
    |                 |                 | le when you use the Payments API. |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-a     | ---             | Specify an alias that will be     |
    | 7852699-80a3-02 |                 | shown in the                      |
    | 5f-4543-c3a2577 |                 | [[]{                              |
    | 347d4_fn_order_ |                 | #UUID-a7852699-80a3-025f-4543-c3a |
    | overview_alias} |                 | 2577347d4_ui_column_name_product} |
    | [Alias for      |                 | [Product]{.guilabel} ]{.phrase}   |
    | orders          |                 | column the                        |
    | overv           |                 | [[]{#                             |
    | iew]{.guilabel} |                 | UUID-a7852699-80a3-025f-4543-c3a2 |
    | ]{.phrase}      |                 | 577347d4_ui_page_orders_overview} |
    |                 |                 | [Orders]{.guilabel} ]{.phrase}    |
    |                 |                 | overview page of your             |
    |                 |                 | [Gambio]{.phrase}                 |
    |                 |                 | [dashboard]{.phrase}.             |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-a7852 | 0               | Specify an additional charge for  |
    | 699-80a3-025f-4 |                 | a payment transaction in the      |
    | 543-c3a2577347d |                 | default currency. If this field   |
    | 4_fn_payment_me |                 | is left empty, no surcharge will  |
    | thod_surcharge} |                 | be added.                         |
    | [Surcha         |                 |                                   |
    | rge]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID       | 0               | Specify the order in which        |
    | -a7852699-80a3- |                 | payment methods are displayed in  |
    | 025f-4543-c3a25 |                 | your checkout.                    |
    | 77347d4_fn_disp |                 |                                   |
    | lay_sort_order} |                 | ::: itemizedlist                  |
    | [Sort order of  |                 | -   The default sort order is the |
    | display in      |                 |     order in which payment        |
    | check           |                 |     methods are displayed in your |
    | out]{.guilabel} |                 |     Mollie dashboard.             |
    | ]{.phrase}      |                 |                                   |
    |                 |                 | -   The lowest value is displayed |
    |                 |                 |     first on your checkout page.  |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    :::
    :::

    \

5.  If [PayPal]{.phrase} isn\'t already activated, activate it using the
    [[]{#UUID-a7852699-80a3-025f-4543-c3a2577347d4_ui_toggle_enable_payment_method}
    [Enable payment method]{.guilabel} ]{.phrase} toggle.

6.  Click
    [[]{#UUID-a7852699-80a3-025f-4543-c3a2577347d4_ui_button_save_settings}
    [Update]{.guilabel} ]{.phrase} to save your settings.
:::

You now offer Mollie [PayPal]{.phrase} as a payment method on the
[checkout page]{.phrase} of your [Gambio]{.phrase} [shop]{.phrase}.
:::
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
##### []{#UUID-fb73873b-fe14-0270-d495-8760eb0e0c02}Enable Przelewy24 {#enable-przelewy24 .title}
:::

</div>
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-6210b8cb-bb99-edee-8eff-0fb9cf6d373f}About [Przelewy24]{.phrase} {#about-przelewy24 .title}
:::

<div>

::: abstract
**Abstract**

[Przelewy24]{.phrase} is the most popular payment method in Poland.
[Przelewy24]{.phrase} makes it possible for customers in Poland to pay
online, via a number of Polish banks, international credit cards and
various other payment methods, for example SMS.
:::

</div>

</div>
:::

Payments using [Przelewy24]{.phrase} are guaranteed and confirmed
immediately, so the payment cannot be reversed by the consumer. In
addition, payments are securely authenticated using
[Przelewy24]{.phrase} 3D-secure. This makes this payment method
particularly suitable for online shops. Read more on the
[[](https://www.mollie.com/en/payments/przelewy24){.link
target="_blank"}[]{#UUID-6210b8cb-bb99-edee-8eff-0fb9cf6d373f_url_przelewy24_page}Mollie
Przelewy24]{#UUID-6210b8cb-bb99-edee-8eff-0fb9cf6d373f_url_przelewy24_page}.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-989fd631-debf-ba72-5e95-c7469703b814}Install [Przelewy24]{.phrase} {#install-przelewy24 .title}
:::

<div>

::: abstract
**Abstract**

Install [Przelewy24]{.phrase} in your [Gambio]{.phrase} [shop]{.phrase}
to offer it in your checkout.
:::

</div>

</div>
:::

Make sure you enable [Przelewy24]{.phrase} in your Mollie Dashboard
under
[[]{#UUID-989fd631-debf-ba72-5e95-c7469703b814_ui_breadcrumb_payment_methods}
[Settings \> Website profiles \> Payment methods]{.guilabel} ]{.phrase}.

To install [Przelewy24]{.phrase} in your [Gambio]{.phrase}
[shop]{.phrase}, follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-989fd631-debf-ba72-5e95-c7469703b814_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-989fd631-debf-ba72-5e95-c7469703b814_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to [Przelewy24]{.phrase}.

    If you see
    [[]{#UUID-989fd631-debf-ba72-5e95-c7469703b814_ui_status_payment_method}
    [Disabled]{.guilabel} ]{.phrase} in the
    [[]{#UUID-989fd631-debf-ba72-5e95-c7469703b814_ui_column_name_mollie_payment_method_status}
    [Mollie status]{.guilabel} ]{.phrase} column, enable
    [Przelewy24]{.phrase} in your Mollie Dashboard before you continue.

4.  Click
    [[]{#UUID-989fd631-debf-ba72-5e95-c7469703b814_ui_button_install}
    [Install]{.guilabel} ]{.phrase}.
:::

You have installed [Przelewy24]{.phrase} in your [Gambio]{.phrase}
[shop]{.phrase}. It will be displayed as a payment method in your
checkout using default settings.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
###### []{#UUID-0b841650-3e18-6610-3236-97ac40a785dc}Configure [Przelewy24]{.phrase} {#configure-przelewy24 .title}
:::

<div>

::: abstract
**Abstract**

Control how [Przelewy24]{.phrase} looks and behaves in your
[Gambio]{.phrase} [shop]{.phrase}.
:::

</div>

</div>
:::

To configure the settings of your Mollie [Przelewy24]{.phrase} payment
method, follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-0b841650-3e18-6610-3236-97ac40a785dc_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-0b841650-3e18-6610-3236-97ac40a785dc_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to [Przelewy24]{.phrase} and click
    [[]{#UUID-0b841650-3e18-6610-3236-97ac40a785dc_ui_button_configure}
    [Configure]{.guilabel} ]{.phrase}.

4.  Click [[]{#UUID-0b841650-3e18-6610-3236-97ac40a785dc_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase} and configure your settings.

    ::: {.table .table-responsive}
    []{#idm46019174191376}
    **Table 14. Apple Pay settings**

    ::: {.table .table-responsive-contents}
    +-----------------+-----------------+-----------------------------------+
    | Setting         | Default value   | Description                       |
    +=================+=================+===================================+
    | [[]{#UUID-      | Default logo    | Upload the image to be displayed  |
    | 0b841650-3e18-6 | imported from   | as the payment method logo on     |
    | 610-3236-97ac40 | Mollie          | your checkout page.               |
    | a785dc_fn_payme |                 |                                   |
    | nt_method_logo} |                 |                                   |
    | [L              |                 |                                   |
    | ogo]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-0b    | ---             | Specify the payment method name   |
    | 841650-3e18-661 |                 | to be displayed on your checkout  |
    | 0-3236-97ac40a7 |                 | page.                             |
    | 85dc_fn_checkou |                 |                                   |
    | t_display_name} |                 |                                   |
    | [Checkout       |                 |                                   |
    | n               |                 |                                   |
    | ame]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-0     | ---             | Specify additional information to |
    | b841650-3e18-66 |                 | be displayed for the payment      |
    | 10-3236-97ac40a |                 | method on your checkout page.     |
    | 785dc_fn_checko |                 |                                   |
    | ut_description} |                 |                                   |
    | [Checkout       |                 |                                   |
    | descript        |                 |                                   |
    | ion]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-0b8   | Payments API    | Specify the Mollie API to be used |
    | 41650-3e18-6610 |                 | for handling transactions in your |
    | -3236-97ac40a78 |                 | web shop:                         |
    | 5dc_fn_transact |                 |                                   |
    | ion_api_method} |                 | ::: itemizedlist                  |
    | [API            |                 | -   [[]                           |
    | met             |                 | (https://docs.mollie.com/referenc |
    | hod]{.guilabel} |                 | e/v2/payments-api/overview){.link |
    | ]{.phrase}      |                 |     target="_blank"}[]{#UUID-     |
    |                 |                 | 0b841650-3e18-6610-3236-97ac40a78 |
    |                 |                 | 5dc_url_dev_payments_api}Payments |
    |                 |                 |     API                           |
    |                 |                 | ]{#UUID-0b841650-3e18-6610-3236-9 |
    |                 |                 | 7ac40a785dc_url_dev_payments_api} |
    |                 |                 |                                   |
    |                 |                 | -   [                             |
    |                 |                 | [](https://docs.mollie.com/refere |
    |                 |                 | nce/v2/orders-api/overview){.link |
    |                 |                 |     target="_blank"}[]{#          |
    |                 |                 | UUID-0b841650-3e18-6610-3236-97ac |
    |                 |                 | 40a785dc_url_dev_order_api}Orders |
    |                 |                 |                                   |
    |                 |                 | API]{#UUID-0b841650-3e18-6610-323 |
    |                 |                 | 6-97ac40a785dc_url_dev_order_api} |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                Klarna payment met |
    |                 |                 | hods only support the Orders API. |
    |                 |                 |   ------------------------        |
    |                 |                 | ------------ -------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | All countries   | Select the countries to be        |
    | 0b841650-3e18-6 | supported       | supported by the                  |
    | 610-3236-97ac40 |                 | [[]{#UU                           |
    | a785dc_fn_suppo |                 | ID-0b841650-3e18-6610-3236-97ac40 |
    | rted_countries} |                 | a785dc_fn_transaction_api_method} |
    | [Allow payment  |                 | [API method]{.guilabel}           |
    | to specific     |                 | ]{.phrase}.                       |
    | countr          |                 |                                   |
    | ies]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | 28              | Specify the length of the order   |
    | 0b841650-3e18-6 |                 | expiry period.                    |
    | 610-3236-97ac40 |                 |                                   |
    | a785dc_fn_order |                 | ::: {.note style="margin-le       |
    | _expiry_period} |                 | ft: 0.5in; margin-right: 0.5in;"} |
    | [Days to        |                 |                                   |
    | exp             |                 |  -------------------------------- |
    | ire]{.guilabel} |                 | ---- ---------------------------- |
    | ]{.phrase}      |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |        This setting is only avail |
    |                 |                 | able when you use the Orders API. |
    |                 |                 |                                   |
    |                 |                 |  -------------------------------- |
    |                 |                 | ---- ---------------------------- |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-      | ---             | Specify the value to be displayed |
    | 0b841650-3e18-6 |                 | in the payment details            |
    | 610-3236-97ac40 |                 | description of a transaction      |
    | a785dc_fn_trans |                 | listed on the                     |
    | action_id_type} |                 | [[]{                              |
    | [Transaction    |                 | #UUID-0b841650-3e18-6610-3236-97a |
    | descript        |                 | c40a785dc_ui_breadcrumb_payments} |
    | ion]{.guilabel} |                 | [Transactions \>                  |
    | ]{.phrase}      |                 | Payments]{.guilabel} ]{.phrase}   |
    |                 |                 | page of your Mollie dashboard.    |
    |                 |                 | The following variables are       |
    |                 |                 | available:                        |
    |                 |                 |                                   |
    |                 |                 | ::: itemizedlist                  |
    |                 |                 | -   {orderNumber}                 |
    |                 |                 |                                   |
    |                 |                 | -   {storeName}                   |
    |                 |                 |                                   |
    |                 |                 | -   {customerFirstname}           |
    |                 |                 |                                   |
    |                 |                 | -   {customerLastname}            |
    |                 |                 |                                   |
    |                 |                 | -   {customerCompany}             |
    |                 |                 |                                   |
    |                 |                 | -   {cartNumber}.                 |
    |                 |                 | :::                               |
    |                 |                 |                                   |
    |                 |                 | ::: {.note style="margin-le       |
    |                 |                 | ft: 0.5in; margin-right: 0.5in;"} |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 |    ![\[Not                        |
    |                 |                 | e\]](../css/image/note.png)  Note |
    |                 |                 |                                   |
    |                 |                 |                                   |
    |                 |                 |      This setting is only availab |
    |                 |                 | le when you use the Payments API. |
    |                 |                 |   -                               |
    |                 |                 | --------------------------------- |
    |                 |                 | -- ------------------------------ |
    |                 |                 | --------------------------------- |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-0     | ---             | Specify an alias that will be     |
    | b841650-3e18-66 |                 | shown in the                      |
    | 10-3236-97ac40a |                 | [[]{                              |
    | 785dc_fn_order_ |                 | #UUID-0b841650-3e18-6610-3236-97a |
    | overview_alias} |                 | c40a785dc_ui_column_name_product} |
    | [Alias for      |                 | [Product]{.guilabel} ]{.phrase}   |
    | orders          |                 | column the                        |
    | overv           |                 | [[]{#                             |
    | iew]{.guilabel} |                 | UUID-0b841650-3e18-6610-3236-97ac |
    | ]{.phrase}      |                 | 40a785dc_ui_page_orders_overview} |
    |                 |                 | [Orders]{.guilabel} ]{.phrase}    |
    |                 |                 | overview page of your             |
    |                 |                 | [Gambio]{.phrase}                 |
    |                 |                 | [dashboard]{.phrase}.             |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID-0b841 | 0               | Specify an additional charge for  |
    | 650-3e18-6610-3 |                 | a payment transaction in the      |
    | 236-97ac40a785d |                 | default currency. If this field   |
    | c_fn_payment_me |                 | is left empty, no surcharge will  |
    | thod_surcharge} |                 | be added.                         |
    | [Surcha         |                 |                                   |
    | rge]{.guilabel} |                 |                                   |
    | ]{.phrase}      |                 |                                   |
    +-----------------+-----------------+-----------------------------------+
    | [[]{#UUID       | 0               | Specify the order in which        |
    | -0b841650-3e18- |                 | payment methods are displayed in  |
    | 6610-3236-97ac4 |                 | your checkout.                    |
    | 0a785dc_fn_disp |                 |                                   |
    | lay_sort_order} |                 | ::: itemizedlist                  |
    | [Sort order of  |                 | -   The default sort order is the |
    | display in      |                 |     order in which payment        |
    | check           |                 |     methods are displayed in your |
    | out]{.guilabel} |                 |     Mollie dashboard.             |
    | ]{.phrase}      |                 |                                   |
    |                 |                 | -   The lowest value is displayed |
    |                 |                 |     first on your checkout page.  |
    |                 |                 | :::                               |
    +-----------------+-----------------+-----------------------------------+
    :::
    :::

    \

5.  If [Przelewy24]{.phrase} isn\'t already activated, activate it using
    the
    [[]{#UUID-0b841650-3e18-6610-3236-97ac40a785dc_ui_toggle_enable_payment_method}
    [Enable payment method]{.guilabel} ]{.phrase} toggle.

6.  Click
    [[]{#UUID-0b841650-3e18-6610-3236-97ac40a785dc_ui_button_save_settings}
    [Update]{.guilabel} ]{.phrase} to save your settings.
:::

You now offer Mollie [Przelewy24]{.phrase} as a payment method on the
[checkout page]{.phrase} of your [Gambio]{.phrase} [shop]{.phrase}.
:::
:::
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
#### []{#UUID-9b46d372-bc9b-a9a3-11b3-26115807fdc3}Customise Mollie status mappings {#customise-mollie-status-mappings .title}
:::

<div>

::: abstract
**Abstract**

Mollie provides a default mapping of Mollie to [Gambio]{.phrase} order
statuses, but you can change them to suit your own needs.
:::

</div>

</div>
:::

::: {.note style="margin-left: 0.5in; margin-right: 0.5in;"}
+:---------------------------------:+:----------------------------------+
| !                                 | Note                              |
| [\[Note\]](../css/image/note.png) |                                   |
+-----------------------------------+-----------------------------------+
|                                   | Changing the standard             |
|                                   | Mollie-[Gambio]{.phrase} status   |
|                                   | mappings may lead to notification |
|                                   | failure. Failed notifications are |
|                                   | logged under                      |
|                                   | [[]{#UUID-9b46d372-bc9b-a         |
|                                   | 9a3-11b3-26115807fdc3_ui_breadcru |
|                                   | mb_mollie_settings_notifications} |
|                                   | [Modules]{.guilabel}]{.phrase}    |
|                                   |                                   |
|                                   | ::: mediaobject                   |
|                                   |   ------------------------        |
|                                   | --------------------------------- |
|                                   |   ![](image/image-missin          |
|                                   | g.png){style="max-width: 20px; "} |
|                                   |   ------------------------        |
|                                   | --------------------------------- |
|                                   | :::                               |
|                                   |                                   |
|                                   | \> Modules-Center \> Mollie \>    |
|                                   | Notifications .                   |
+-----------------------------------+-----------------------------------+
:::

Mollie uses its own statuses to notify your Gambio shop of order or
payment updates. To ensure your Gambio shop successfully processes the
updates, the Mollie plugin automatically maps the statuses upon
installation. When Mollie sends order and payment updates to your
[Gambio]{.phrase} [shop]{.phrase}, it uses its own standard Mollie
statuses in its update notifications. When you install Mollie, the
necessary mappings are automatically created in your [Gambio]{.phrase}
[shop]{.phrase} so that it can successfully process the updates.

::: {.table .table-responsive}
[]{#idm46019174124880}

**Table 15. Default status mappings**

::: {.table .table-responsive-contents}
+-----------------------------------+-----------------------------------+
| Gambio status                     | Mollie status                     |
+===================================+===================================+
| Status Created                    | Created (Mollie)                  |
+-----------------------------------+-----------------------------------+
| Status Authorized                 | Authorized (Mollie)               |
+-----------------------------------+-----------------------------------+
| Status Paid                       | Paid (Mollie)                     |
+-----------------------------------+-----------------------------------+
| Status Refunded                   | Refunded (Mollie)                 |
+-----------------------------------+-----------------------------------+
:::
:::

\

This is where I\'d add the disclaimer that\'s currently in the prereq
section, preceded by \"You can change the status mapping as needed.\"

To change the Mollie-Gambio status mappings, follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-9b46d372-bc9b-a9a3-11b3-26115807fdc3_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-9b46d372-bc9b-a9a3-11b3-26115807fdc3_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to the
    [[]{#UUID-9b46d372-bc9b-a9a3-11b3-26115807fdc3_ui_title_order_statuses}
    [Order statuses]{.guilabel} ]{.phrase} section, and change the
    status name in the drop-down menu next to the [Gambio]{.phrase}
    status you want.
:::

You have changed the Mollie-Gambio status mapping.
:::
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
### []{#UUID-74f90ceb-22c7-e7bd-1bae-916c09e34dd5}Test Mollie {#test-mollie .title}
:::

</div>
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
#### []{#UUID-7bf6d880-c93f-98bb-2fc3-cc2731388e3e}Test Mollie end to end {#test-mollie-end-to-end .title}
:::

<div>

::: abstract
**Abstract**

Before you go live, use Mollie\'s test mode to verify that Mollie
payment methods are working correctly in your [Gambio]{.phrase}
[shop]{.phrase}.
:::

</div>

</div>
:::

When your Mollie plugin is in test mode, you can make payments in your
[Gambio]{.phrase} [shop]{.phrase} without any real money being
transferred. Mollie simulates test payments and, during the payment
simulation, provides you with an extra page that you can use to see what
happens when a payment transaction succeeds, fails, expires, etc.

To verify that Mollie payment methods are working correctly, follow the
steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-7bf6d880-c93f-98bb-2fc3-cc2731388e3e_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-7bf6d880-c93f-98bb-2fc3-cc2731388e3e_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Switch on the
    [[]{#UUID-7bf6d880-c93f-98bb-2fc3-cc2731388e3e_ui_toggle_test_mode}
    [Test mode]{.guilabel} ]{.phrase} toggle.

4.  Make a test purchase in your [Gambio]{.phrase} [shop]{.phrase}.

    After clicking to pay, you will see the following page, which won\'t
    be displayed during real transactions.

    ::: mediaobject
    ![Test_page.png](image/16218b596b98c3.png){style=""}
    :::

5.  Select the payment status that you wantand click
    [[]{#UUID-7bf6d880-c93f-98bb-2fc3-cc2731388e3e_ui_button_continue}
    [Continue]{.guilabel} ]{.phrase}.
:::

If everything went well, you will see a page informing you that the test
order was successful.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
#### []{#UUID-e296392e-fa6e-fe32-2f0e-14ed99b7c639}Get Mollie notifications in test {#get-mollie-notifications-in-test .title}
:::

<div>

::: abstract
**Abstract**

How to enable your testing environments to receive notifications from
Mollie.
:::

</div>

</div>
:::

Whenever there is an order or payment update, Mollie sends a \"webhook
call\" to notify your Gambio shop. To receive these updates, you
normally don\'t have to do anything extra; Mollie sets everything up for
you.

However, if you are in a testing or staging environment, you will need
to ask your server administrator to do the following:

::: itemizedlist
-   Make the following URL publicly available:
    `http(s)://{{your-domain}}/shop.php?do=MollieWebhook`{.literal}

-   Create a white list for the [Mollie IP
    range](https://help.mollie.com/hc/en-us/articles/213470829){.link
    target="_blank"}.
:::
:::
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
### []{#UUID-627e47df-9fa6-2b5b-f67b-37886137ef67}Go live with Mollie {#go-live-with-mollie .title}
:::

<div>

::: abstract
**Abstract**

Switch off Mollie test mode to go live.
:::

</div>

</div>
:::

When your Mollie plugin is in test mode, payments in your
[Gambio]{.phrase} [shop]{.phrase} will not result in real money being
transferred. To make sure that payments occur for real, you need to
switch off test mode.

To go live with Mollie, follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-627e47df-9fa6-2b5b-f67b-37886137ef67_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-627e47df-9fa6-2b5b-f67b-37886137ef67_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Switch off the
    [[]{#UUID-627e47df-9fa6-2b5b-f67b-37886137ef67_ui_toggle_test_mode}
    [Test mode]{.guilabel} ]{.phrase} toggle.
:::

When customers pay on checkout, real sums of money will be transferred
and you will incur Mollie costs for payment. See the
[[](https://www.mollie.com/en/pricing/){.link
target="_blank"}[]{#UUID-627e47df-9fa6-2b5b-f67b-37886137ef67_url_mollie_pricing_page}Mollie
pricing]{#UUID-627e47df-9fa6-2b5b-f67b-37886137ef67_url_mollie_pricing_page}
for more information.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
### []{#UUID-81fbe28a-049e-3649-fc43-aa38a49525ac}Manage orders with Mollie {#manage-orders-with-mollie .title}
:::

</div>
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
#### []{#UUID-0626dff1-5dee-5f17-b2b4-4e84ea6a859a}Issue refunds {#issue-refunds .title}
:::

</div>
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
##### []{#UUID-77e7b6af-d545-d9db-a2a2-8cf5f68ad197}About refunds {#about-refunds .title}
:::

<div>

::: abstract
**Abstract**

Refunds can be issued for payments made with Mollie.
:::

</div>

</div>
:::

Provided customers pay for a product using a Mollie payment method, you
can issue refunds straight from your [Gambio]{.phrase}
[dashboard]{.phrase}. Check out
[[](https://help.mollie.com/hc/en-us/sections/360004838220-Refunds){.link
target="_blank"}[]{#UUID-77e7b6af-d545-d9db-a2a2-8cf5f68ad197_url_refunds}Refunds]{#UUID-77e7b6af-d545-d9db-a2a2-8cf5f68ad197_url_refunds}
in the general Mollie knowledge base for in-depth information on how
Mollie refunds work.

Depending on which API you specified in the settings of a payment
method, you will be able to refund payment for each item in an order
(Orders API) or for the order as a whole (Payments API).
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
##### []{#UUID-acf4e391-7de9-9546-dbc3-c91fa8838011}Refund with Orders API {#refund-with-orders-api .title}
:::

<div>

::: abstract
**Abstract**

Refund payments for individual items in an order or the order as a
whole.
:::

</div>

</div>
:::

If you specified the Orders API in the settings of a payment method, you
will be able to issue a refund for the order as a whole, or for
individual items in the order.

To issue a refund for payments made with the Orders API, follow the
steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-acf4e391-7de9-9546-dbc3-c91fa8838011_ui_breadcrumb_orders_orders}
    [Orders]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Orders .

2.  Click the order number to view the [order details]{.phrase}.

3.  Scroll down to
    [[]{#UUID-acf4e391-7de9-9546-dbc3-c91fa8838011_ui_title_mollie_payment_information}
    [Mollie Payment Information]{.guilabel} ]{.phrase} and click
    [[]{#UUID-acf4e391-7de9-9546-dbc3-c91fa8838011_ui_button_refunds}
    [Refunds]{.guilabel} ]{.phrase}.

4.  For each item listed, type in the quantity to refund.

5.  Click
    [[]{#UUID-acf4e391-7de9-9546-dbc3-c91fa8838011_ui_button_refund}
    [Refund]{.guilabel} ]{.phrase}.
:::

You have issued a full or partial refund for an order.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
##### []{#UUID-f083cbdf-a5d0-9920-77ed-c5f781374481}Refund with Payments API {#refund-with-payments-api .title}
:::

<div>

::: abstract
**Abstract**

Refund payment for a whole order.
:::

</div>

</div>
:::

If you specified the Payments API in the settings of a payment method,
you will be able to issue a refund for the order as a whole.

To issue a refund for payments made with the Paymernts API, follow the
steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-f083cbdf-a5d0-9920-77ed-c5f781374481_ui_breadcrumb_orders_orders}
    [Orders]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Orders .

2.  Click the order number to view the [order details]{.phrase}.

3.  Scroll down to
    [[]{#UUID-f083cbdf-a5d0-9920-77ed-c5f781374481_ui_title_mollie_payment_information}
    [Mollie Payment Information]{.guilabel} ]{.phrase} and click
    [[]{#UUID-f083cbdf-a5d0-9920-77ed-c5f781374481_ui_button_refunds}
    [Refunds]{.guilabel} ]{.phrase}.

4.  (Optional) Change the amount to be refunded.

    By default, the
    [[]{#UUID-f083cbdf-a5d0-9920-77ed-c5f781374481_ui_button_refund_amount}
    [Refund amount]{.guilabel} ]{.phrase} field will contain the full
    amount paid.

5.  (Optional) Type in the reason for the refund.

6.  Click
    [[]{#UUID-f083cbdf-a5d0-9920-77ed-c5f781374481_ui_button_refund}
    [Refund]{.guilabel} ]{.phrase}.
:::

You have issued a partial or full refund for an order.
:::
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
#### []{#UUID-aa69b05e-3cd7-5d1e-31a7-58c71c37332d}Send payment request {#send-payment-request .title}
:::

<div>

::: abstract
**Abstract**

Send [Mollie payment requests](){.link} to your customers directly from
your [Gambio]{.phrase} [shop]{.phrase} using payment links.
:::

</div>

</div>
:::

If an order has been created but the customer concerned did not pay, you
can generate a payment link from your [Gambio]{.phrase}
[dashboard]{.phrase}\'s [order details]{.phrase} page and send it to
your customer. The link will direct them to the checkout page of the
order concerned, where they can pay.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-aa69b05e-3cd7-5d1e-31a7-58c71c37332d_ui_breadcrumb_orders_orders}
    [Orders]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Orders .

2.  Click the order number to view the [order details]{.phrase}.

3.  Scroll down to
    [[]{#UUID-aa69b05e-3cd7-5d1e-31a7-58c71c37332d_ui_title_mollie_payment_information}
    [Mollie Payment Information]{.guilabel} ]{.phrase} and click
    [[]{#UUID-aa69b05e-3cd7-5d1e-31a7-58c71c37332d_ui_button_payment_link}
    [Payment link]{.guilabel} ]{.phrase}.

    A popup appears with a payment link that you can copy and send to
    your customer.
:::

You have generated a payment link that you can use to request your
customer to pay for an order.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
#### []{#UUID-e7a898b5-ea3b-632f-fab0-dd39c34128c4}Manage shipments {#manage-shipments .title}
:::

<div>

::: abstract
**Abstract**

View the shipping information that Mollie\'s
[[](https://docs.mollie.com/reference/v2/orders-api/overview){.link
target="_blank"}[]{#UUID-e7a898b5-ea3b-632f-fab0-dd39c34128c4_url_dev_order_api}Orders
API]{#UUID-e7a898b5-ea3b-632f-fab0-dd39c34128c4_url_dev_order_api}
offers in the details of your [Gambio]{.phrase} order and initiate
partial shipments.
:::

</div>

</div>
:::

If you want to receive shipping updates from Mollie, make sure you
specify the
[[](https://docs.mollie.com/reference/v2/orders-api/overview){.link
target="_blank"}[]{#UUID-e7a898b5-ea3b-632f-fab0-dd39c34128c4_url_dev_order_api}Orders
API]{#UUID-e7a898b5-ea3b-632f-fab0-dd39c34128c4_url_dev_order_api} in
your payment method settings.

When you use the
[[](https://docs.mollie.com/reference/v2/orders-api/overview){.link
target="_blank"}[]{#UUID-e7a898b5-ea3b-632f-fab0-dd39c34128c4_url_dev_order_api}Orders
API]{#UUID-e7a898b5-ea3b-632f-fab0-dd39c34128c4_url_dev_order_api},
Mollie adds information on shipments to its regular payment information.
The information provided shows you which items in an order have been
shipped, and which still have to be shipped. You can also send partial
shipments that haven\'t been sent yet.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-e7a898b5-ea3b-632f-fab0-dd39c34128c4_ui_breadcrumb_orders_orders}
    [Orders]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Orders .

2.  Click the order number to view the [order details]{.phrase}.

3.  Scroll down to the
    [[]{#UUID-e7a898b5-ea3b-632f-fab0-dd39c34128c4_ui_title_mollie_payment_information}
    [Mollie Payment Information]{.guilabel} ]{.phrase} section and click
    the
    [[]{#UUID-e7a898b5-ea3b-632f-fab0-dd39c34128c4_ui_button_shipments}
    [Shipments]{.guilabel} ]{.phrase} button.

4.  If there are any partial shipments that you want to send, type in
    the [[]{#UUID-e7a898b5-ea3b-632f-fab0-dd39c34128c4_ui_field_carrier}
    [Carrier]{.guilabel} ]{.phrase},
    [[]{#UUID-e7a898b5-ea3b-632f-fab0-dd39c34128c4_ui_field_tracking_code}
    [Tracking code]{.guilabel} ]{.phrase}
    and[[]{#UUID-e7a898b5-ea3b-632f-fab0-dd39c34128c4_ui_tracking_url}
    [Tracking URL]{.guilabel} ]{.phrase}, and click
    [[]{#UUID-e7a898b5-ea3b-632f-fab0-dd39c34128c4_ui_button_submit_shipment}
    [Submit shipment]{.guilabel} ]{.phrase}.
:::

You see a list of the shipped and unshipped items, and, if relevant, you
have initiated partial shipments.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
#### []{#UUID-c12982f1-e33c-c61d-cec0-8fe30d16f474}View Mollie notifications {#view-mollie-notifications .title}
:::

<div>

::: abstract
**Abstract**

The Mollie [module]{.phrase} page in your [Gambio]{.phrase}
[dashboard]{.phrase} displays a list of all the notifications your
[shop]{.phrase} has received from Mollie, including any error messages.
:::

</div>

</div>
:::

To view Mollie notifications, follow the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-c12982f1-e33c-c61d-cec0-8fe30d16f474_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the module list and click
    [[]{#UUID-c12982f1-e33c-c61d-cec0-8fe30d16f474_ui_button_edit}
    [Edit]{.guilabel} ]{.phrase}.

3.  Scroll down to the
    [[]{#UUID-c12982f1-e33c-c61d-cec0-8fe30d16f474_ui_title_notifications}
    [Notifications]{.guilabel} ]{.phrase} section of the page.
:::

You see a list of the notifications that your [Gambio]{.phrase}
[shop]{.phrase} has received from Mollie.
:::
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
### []{#UUID-d362e05f-a150-15c6-7aa7-096f5a21e0cc}Troubleshoot Mollie {#troubleshoot-mollie .title}
:::

</div>
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
#### []{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff}General troubleshooting procedure {#general-troubleshooting-procedure .title}
:::

<div>

::: abstract
**Abstract**

This general troubleshooting procedure is a good first step in solving
problems when running Mollie Payments for [Gambio]{.phrase}.
:::

</div>

</div>
:::

Problems running Mollie Payments for [Gambio]{.phrase} often result from
incorrect configurationof the various parameters that control its
behaviour. The following steps address most of the issues that we see
occurring in practice and are a good place to start troubleshooting.

::: procedure
1.  [**Verify that your API keys are working**]{.bold .bold}

    For your maximum security, API calls from your [Gambio]{.phrase}
    [shop]{.phrase} to Mollie are authenticated and authorised through
    API keys. Mollie uses two keys for this purpose, a live API key and
    a test API key.

    a.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
        [[]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_ui_breadcrumb_modules_modules-center}
        [Modules]{.guilabel}]{.phrase}

        ::: mediaobject
          ---------------------------------------------------------
          ![](image/image-missing.png){style="max-width: 20px; "}
          ---------------------------------------------------------
        :::

        \> Modules-Center .

    b.  Select Mollie from the module list and click
        [[]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_ui_button_edit}
        [Edit]{.guilabel} ]{.phrase}.

    c.  Click
        [[]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_ui_button_verify_token}
        [Verify token]{.guilabel} ]{.phrase}.

    If you see \"A connection was successfully established\" for each
    key, your API keys are working properly.

2.  [**Make sure payment methods are enabled in your Mollie
    account**]{.bold .bold}

    Although you may have activated Mollie payment methods in your
    [Gambio]{.phrase} [shop]{.phrase}, they won\'t work unless they are
    enabled in your Mollie account as well.

    a.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
        [[]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_ui_breadcrumb_modules_modules-center}
        [Modules]{.guilabel}]{.phrase}

        ::: mediaobject
          ---------------------------------------------------------
          ![](image/image-missing.png){style="max-width: 20px; "}
          ---------------------------------------------------------
        :::

        \> Modules-Center .

    b.  Select Mollie from the module list and click
        [[]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_ui_button_edit}
        [Edit]{.guilabel} ]{.phrase}.

    c.  Scroll down to the
        [[]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_ui_title_payment_methods}
        [Payment methods]{.guilabel} ]{.phrase} section and check the
        value in the
        [[]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_ui_column_name_mollie_payment_method_status}
        [Mollie status]{.guilabel} ]{.phrase} column of the payment
        method list.

    d.  If you see
        [[]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_ui_status_payment_method}
        [Disabled]{.guilabel} ]{.phrase}, log in to your Mollie
        Dashboard, and go to
        [[]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_ui_breadcrumb_payment_methods}
        [Settings \> Website profiles \> Payment methods]{.guilabel}
        ]{.phrase}.

    e.  Switch on the toggles next to the payment methods you want to
        enable in your [Gambio]{.phrase} [shop]{.phrase}.

3.  [**Make sure payment methods are activated in your [Gambio]{.phrase}
    [shop]{.phrase}** ]{.bold .bold}

    a.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
        [[]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_ui_breadcrumb_modules_modules-center}
        [Modules]{.guilabel}]{.phrase}

        ::: mediaobject
          ---------------------------------------------------------
          ![](image/image-missing.png){style="max-width: 20px; "}
          ---------------------------------------------------------
        :::

        \> Modules-Center .

    b.  Select Mollie from the module list and click
        [[]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_ui_button_edit}
        [Edit]{.guilabel} ]{.phrase}.

    c.  Scroll down to the
        [[]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_ui_title_payment_methods}
        [Payment methods]{.guilabel} ]{.phrase} section and check the
        value in the
        [[]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_ui_column_name_gambio_payment_method_status}
        [Gambio status]{.guilabel} ]{.phrase} column of the payment
        method list.

    d.  If you see
        [[]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_ui_gambio_status_payment_method}
        [Inactive]{.guilabel} ]{.phrase} here, click
        [[]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_ui_button_configure}
        [Configure]{.guilabel} ]{.phrase} next to the payment method and
        then[[]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_ui_button_edit}
        [Edit]{.guilabel} ]{.phrase}.

    e.  Scroll down to the
        [[]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_ui_toggle_enable_payment_method}
        [Enable payment method]{.guilabel} ]{.phrase} toggle, switch it
        on, and click
        [[]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_ui_button_save_settings}
        [Update]{.guilabel} ]{.phrase}.

4.  [**Verify that payment amounts are within bank limits**]{.bold
    .bold}

    To cover costs or reduce risk, banks impose minimum and maximum
    limits onthe amounts that can be paid with certain payment methods.
    Read
    our[[](https://help.mollie.com/hc/en-us/articles/115000667365-What-is-the-minimum-and-maximum-amount-per-payment-method-){.link
    target="_blank"}[]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_url_payment_method_limits}Payment
    method
    limits]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_url_payment_method_limits}support
    article to see which limits Mollie applies.

5.  [**Examine Mollie payment notifications** ]{.bold .bold}

    If a payment transaction fails, Mollie sends the reason for failure
    to your [Gambio]{.phrase} [shop]{.phrase}.

    a.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
        [[]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_ui_breadcrumb_modules_modules-center}
        [Modules]{.guilabel}]{.phrase}

        ::: mediaobject
          ---------------------------------------------------------
          ![](image/image-missing.png){style="max-width: 20px; "}
          ---------------------------------------------------------
        :::

        \> Modules-Center .

    b.  Select Mollie from the module list and click
        [[]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_ui_button_edit}
        [Edit]{.guilabel} ]{.phrase}.

    c.  Scroll down to the
        [[]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_ui_title_notifications}
        [Notifications]{.guilabel} ]{.phrase} section and examine the
        information you see in the
        [[]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_ui_column_name_details}Details]{.phrase}
        column of the order concerned.

6.  [**Examine[Gambio]{.phrase} log files**]{.bold .bold}

    [Gambio]{.phrase} log files record every action and event that take
    place in your [Gambio]{.phrase} [shop]{.phrase}. The logs provide
    information on what might have gone wrong, and are sometimes
    requested by our
    [[](https://www.mollie.com/uk/contact/merchants){.link
    target="_blank"}[]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_url_mollie_contact_page}Customer
    Success
    team]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_url_mollie_contact_page}
    for analysis. There are three different logs available: \"admin\",
    \"php-error-handler\", and \"mollie\".

    a.  The \"mollie\" log provides event details specific to Mollie
        Payments for [Gambio]{.phrase}. To access the log, open your FTP
        client and go to the log files in your [Gambio]{.phrase}
        installation folder:
        `<path_to_gambio_installation>/logfiles`{.literal}.

    b.  The \"admin\" and \"php-error-handler\" logs contain general
        events and errors in your [Gambio]{.phrase} [shop]{.phrase}. To
        consult these logs, go toyour [Gambio]{.phrase}
        [dashboard]{.phrase} \>
        [[]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_ui_breadcrumb_toolkit_showlogs}
        [Toolkit]{.guilabel}]{.phrase}

        ::: mediaobject
          ---------------------------------------------------------
          ![](image/image-missing.png){style="max-width: 20px; "}
          ---------------------------------------------------------
        :::

        \> Show logs .
:::

The above steps should have helped you to locate the source of the
problems you are experiencing. If not, consult our more specialised
troubleshooting articles, or contact our
[[](https://www.mollie.com/uk/contact/merchants){.link
target="_blank"}[]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_url_mollie_contact_page}Customer
Success
team]{#UUID-fe6705b6-8536-3bce-6261-122d8c4934ff_url_mollie_contact_page}.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
#### []{#UUID-0368f946-e991-8b69-9e33-de711653771f}Order or payment status not updated in [shop]{.phrase} {#order-or-payment-status-not-updated-in-shop .title}
:::

<div>

::: abstract
**Abstract**

How to fix Mollie payment status not being updated in your
[Gambio]{.phrase} [shop]{.phrase}.
:::

</div>

</div>
:::

When the status of an order or payment changes, Mollie sends
notification to your website using a \"webhook call\". If the status of
the order or payment in your [shop]{.phrase} is not updated, either your
website was unable to process the notification, or the webhook call
failed.

To find out why a status update failed, try the following steps:

::: procedure
1.  Verify that you have entered the correct API keys in your
    [shop]{.phrase}.

    Your [shop]{.phrase}\'s Mollie API keys are located in your
    [Gambio]{.phrase} [dashboard]{.phrase} on the Mollie settings page
    ([[]{#UUID-0368f946-e991-8b69-9e33-de711653771f_ui_breadcrumb_mollie_settings}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center \> Mollie ). Make sure they are the same as the
    API keys located in your Mollie dashboard under
    [[]{#UUID-0368f946-e991-8b69-9e33-de711653771f_ui_breadcrumb_api_keys}
    [Developers \> API keys]{.guilabel} ]{.phrase}.

2.  Verify that your website is [not]{.italic .italic} running in
    maintenance mode.

    Mollie cannot access your website when it is running in maintenance
    mode. To make sure your [shop]{.phrase}is not in maintenance mode,
    follow the steps below.

    a.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
        [[]{#UUID-0368f946-e991-8b69-9e33-de711653771f_ui_breadcrumb_content_shop_online_offline}
        [Content ]{.guilabel}]{.phrase}

        ::: mediaobject
          ---------------------------------------------------------
          ![](image/image-missing.png){style="max-width: 20px; "}
          ---------------------------------------------------------
        :::

        \> Shop Online/Offline .

    b.  Switch on the
        [[]{#UUID-0368f946-e991-8b69-9e33-de711653771f_ui_toggle_actual_shopstatus}
        [Actual shopstatus]{.guilabel} ]{.phrase} toggle.

    c.  Click
        [[]{#UUID-0368f946-e991-8b69-9e33-de711653771f_ui_button_save}
        [Save]{.guilabel} ]{.phrase}.

3.  Verify that the webhook call concerned succeeded.

    a.  Log in to your Mollie dashboard.

    b.  Click Orders in the left navigation bar to go to the Orders
        page.

    c.  Click the order concerned.

    d.  Check the status of the webhook call.

    e.  If the call was unsuccessful, contact our
        [[](https://www.mollie.com/uk/contact/merchants){.link
        target="_blank"}[]{#UUID-0368f946-e991-8b69-9e33-de711653771f_url_mollie_contact_page}Customer
        Success
        team]{#UUID-0368f946-e991-8b69-9e33-de711653771f_url_mollie_contact_page}.

4.  Verify that your shop could process the notification.

    If your [shop]{.phrase} successfully received a notification from
    Mollie but could not process it, it will display the reason in your
    [Gambio]{.phrase} [dashboard]{.phrase} in the Notifications section
    at the bottom of the Mollie settings page
    ([[]{#UUID-0368f946-e991-8b69-9e33-de711653771f_ui_breadcrumb_mollie_settings}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center \> Mollie ).
:::

If the above doesn\'t help you solve the problem, and none of the more
specific troubleshooting procedures apply, contact our
[[](https://www.mollie.com/uk/contact/merchants){.link
target="_blank"}[]{#UUID-0368f946-e991-8b69-9e33-de711653771f_url_mollie_contact_page}Customer
Success
team]{#UUID-0368f946-e991-8b69-9e33-de711653771f_url_mollie_contact_page}.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
#### []{#UUID-0121be53-dc49-8a36-d928-4473cf44ef64}Payment methods not visible {#payment-methods-not-visible .title}
:::

<div>

::: abstract
**Abstract**

How to ensure all Mollie payment methods appear in your
[Gambio]{.phrase} [dashboard]{.phrase}.
:::

</div>

</div>
:::

If Mollie payment methods are not visible in your [Gambio]{.phrase}
[dashboard]{.phrase}, you have most probably not enabled the payment
methods concerned in your Mollie dashboard.

::: procedure
1.  Make sure the payment methods that you want to offer in your
    checkout are enabled in the Mollie Dashboard as described in [Enable
    Mollie payment methods](Enable_Mollie_payment_methods.ditamap){.link
    target="_blank"}.

2.  Trigger a refresh of the Mollie payment methods list.

    a.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
        [[]{#UUID-0121be53-dc49-8a36-d928-4473cf44ef64_ui_breadcrumb_modules_modules-center}
        [Modules]{.guilabel}]{.phrase}

        ::: mediaobject
          ---------------------------------------------------------
          ![](image/image-missing.png){style="max-width: 20px; "}
          ---------------------------------------------------------
        :::

        \> Modules-Center .

    b.  Select Mollie from the module list and click
        [[]{#UUID-0121be53-dc49-8a36-d928-4473cf44ef64_ui_button_edit}
        [Edit]{.guilabel} ]{.phrase}.

    c.  Copy either the live API key or test API key from your Mollie
        account and paste it into its respective field.

        You\'ll find the API keys in your Mollie dashboard under
        [[]{#UUID-0121be53-dc49-8a36-d928-4473cf44ef64_ui_breadcrumb_api_keys}
        [Developers \> API keys]{.guilabel} ]{.phrase}.

    d.  Change the setting of the [Test
        mode](/document/preview/576#UUID-913709e1-1afc-26af-38de-0c60c0f5fcb2){.link
        .linktextconsumer target="_blank"} toggle: if it\'s on, toggle
        it off; if it\'s off, toggle it
        on.[[]{#UUID-0121be53-dc49-8a36-d928-4473cf44ef64_N6218b5953f156}Gambio
        UI names]{.linktextprovider .linktextprovider
        style="display:none !important;"}

    e.  Click
        [[]{#UUID-0121be53-dc49-8a36-d928-4473cf44ef64_ui_button_save_changes}Save
        changes]{.phrase} and then
        [[]{#UUID-0121be53-dc49-8a36-d928-4473cf44ef64_ui_button_cancel}
        [Cancel]{.guilabel} ]{.phrase} to return to the
        [[]{#UUID-0121be53-dc49-8a36-d928-4473cf44ef64_ui_page_modules-center}
        [Modules-center]{.guilabel} ]{.phrase}.

    f.  Select [Mollie]{.guilabel} from the list, and click
        [[]{#UUID-0121be53-dc49-8a36-d928-4473cf44ef64_ui_button_uninstall}
        [Uninstall]{.guilabel} ]{.phrase}.

    g.  Click
        [[]{#UUID-0121be53-dc49-8a36-d928-4473cf44ef64_ui_button_install}
        [Install]{.guilabel} ]{.phrase}.
:::

The missing payment methods are now visible in the Mollie payment
methods list.
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
#### []{#UUID-e19f5441-29a5-1612-c2e5-4a145bb76bdd}Mollie log file issues {#mollie-log-file-issues .title}
:::

<div>

::: abstract
**Abstract**

How to avoid hosting web space problems by reducing the size of your log
files.
:::

</div>

</div>
:::

::: itemizedlist
-   You need a REST client such as Postman to send a request to the
    Mollie API.

-   You need to know your live API key to authorise your method request.
    You will find your API keys in your Mollie dashboard under
    [[]{#UUID-e19f5441-29a5-1612-c2e5-4a145bb76bdd_ui_breadcrumb_api_keys}
    [Developers \> API keys]{.guilabel} ]{.phrase}.
:::

By default, the Mollie plugin logs as much payment transaction
information as possible to help you solve any problems that may arise.
The more payment transactions your [Gambio]{.phrase} [shop]{.phrase}
processes, the bigger your Mollie log file grows and you may run up
against the limits of your hosting web space. To reduce the size of the
file, follow the steps below to eliminate debugging information so that
only warnings and errors are logged.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-e19f5441-29a5-1612-c2e5-4a145bb76bdd_ui_breadcrumb_toolkit_showlogs}
    [Toolkit]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Show logs .

    You see a URL with the following form in your browser address bar:
    `https://[domain name]/admin/admin.php?do=Logging`{.literal}

2.  In the URL, replace `Logging`{.literal} with
    `MollieSupport`{.literal} and press [Enter]{.guilabel}.

    You see the contents of the Mollie log file:

    ::: mediaobject
    ![Mollie_logfile_isDebugModeEnabledOn.png](image/16218b596bcba6.png){style=""}
    :::

    Note the value of the `isDebugModeEnabled`{.literal} key. If this is
    `true`{.literal}, you need to change it to `false`{.literal} by
    continuing with the steps below. If it is already `false`{.literal},
    then you will not be able to reduce the size of the log file any
    further; you can stop following this procedure.

3.  Open your REST client and create a POST request to the API method
    that changes the value of the `isDebugModeEnabled`{.literal} key to
    `false`{.literal}.

    ::: {.table .table-responsive}
    []{#idm46019173751632}
    **Table 16. POST parameters**

    ::: {.table .table-responsive-contents}
    +-----------------------------------+-----------------------------------+
    | Parameter                         | Value                             |
    +===================================+===================================+
    | Authorisation type                | Bearer token                      |
    +-----------------------------------+-----------------------------------+
    | Token                             | \[your Mollie API key\]           |
    +-----------------------------------+-----------------------------------+
    | Request URL                       | `https://[domain name]/admin/admi |
    |                                   | n.php?do=MollieSupport`{.literal} |
    +-----------------------------------+-----------------------------------+
    | Request body                      | `{"isDebu                         |
    |                                   | gModeEnabled"="false"}`{.literal} |
    +-----------------------------------+-----------------------------------+
    :::
    :::

    \

4.  Send the request.
:::

If you follow steps 1 and 2 above, you see that the value of the
`isDebugModeEnabled`{.literal} key is now `false`{.literal}.

::: mediaobject
![Mollie_logfile_isDebugModeEnabledOff.png](image/16218b596beb61.png){style=""}
:::
:::

::: {.section lang="en" dir="ltr"}
::: titlepage
<div>

::: title
#### []{#UUID-936d977b-82bb-0e72-d9ca-39b98d5225bc}Uninstall Mollie {#uninstall-mollie .title}
:::

<div>

::: abstract
**Abstract**

Sometimes you may need to uninstall and re-install Mollie when you\'re
trying to troubleshoot. If so, this is how to do it.
:::

</div>

</div>
:::

To completely uninstall Mollie from your [Gambio]{.phrase}
[shop]{.phrase}, you will need an FTP client such as Filezilla, Free
FTP, Cyberduck, or WinSCP.

Completely uninstalling Mollie is not merely a question of clicking the
[[]{#UUID-936d977b-82bb-0e72-d9ca-39b98d5225bc_ui_button_uninstall}
[Uninstall]{.guilabel} ]{.phrase} button, you also need to remove it
from the [module]{.phrase} list in your [Gambio]{.phrase}
[dashboard]{.phrase}.

To uninstall Mollie from your [Gambio]{.phrase} [shop]{.phrase}, follow
the steps below.

::: procedure
1.  Log in to your [Gambio]{.phrase} [dashboard]{.phrase} and go to
    [[]{#UUID-936d977b-82bb-0e72-d9ca-39b98d5225bc_ui_breadcrumb_modules_modules-center}
    [Modules]{.guilabel}]{.phrase}

    ::: mediaobject
      ---------------------------------------------------------
      ![](image/image-missing.png){style="max-width: 20px; "}
      ---------------------------------------------------------
    :::

    \> Modules-Center .

2.  Select Mollie from the the [module]{.phrase} list and click
    [[]{#UUID-936d977b-82bb-0e72-d9ca-39b98d5225bc_ui_button_uninstall}
    [Uninstall]{.guilabel} ]{.phrase}.

    This uninstalls Mollie, but you still need to remove it from the the
    [module]{.phrase} list.

3.  Using an FTP client, remove the Mollie module folder from the
    [GXModules]{.guilabel}folder on your web server.
:::

Mollie is uninstalled from your [Gambio]{.phrase} [shop]{.phrase}, and
you no longer see it listed as a module in your[Gambio]{.phrase}
[dashboard]{.phrase}.
:::
:::
:::

::: navfooter

------------------------------------------------------------------------

  ------------------------------------------------------------------------ --------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------
  [Prev](UUID-7fa2133f-02f5-972d-b62b-b48760dee876.html){accesskey="p"}     [Up](UUID-7fa2133f-02f5-972d-b62b-b48760dee876.html){accesskey="u"}     [Next](UUID-2e646b2b-15bc-ee76-05c7-3d90a790aa6d.html#UUID-761c8e5a-ca87-60a5-d16e-a4474cb9de3f){accesskey="n"}
  Gambio EN documentation                                                                  [Home](index-en.html){accesskey="h"}                                                                                                               About Mollie payments
  ------------------------------------------------------------------------ --------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------
:::

