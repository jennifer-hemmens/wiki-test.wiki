# Mollie Payments for Gambio

## About Mollie payments

Install the Mollie Payments for Gambio module, and start accepting
online payments with all major payment methods within minutes. Mollie
supports both domestic and international payments, maximising security,
and reducing your administrative load.

At Mollie you only pay for successful transactions. There are no minimum
or hidden costs, and you can opt out of the contract at any time, free
of obligation. Read more about our pricing model on [Mollie
pricing](https://www.mollie.com/en/pricing/).

## Create a Mollie account

To create a Mollie account, you need the following:

  - Your Chamber of Commerce details

  - Your
    [stakeholder](https://help.mollie.com/hc/en-us/articles/4405750362642)
    details

  - Your website details

  - Your bank account details

  - A photo or scan of your passport, identity card, or residence permit

To process payments through Mollie, you need a Mollie account to
retrieve the API keys used to authorise your Gambio shop. Your Mollie
account also enables you to manage transactions as a backup to Gambio.

To create a Mollie account, follow the steps below.

Gather the information listed in [?xml\_title](#).

Follow the procedure described in the Mollie Knowledge Base article [How
do I create an
account?](https://help.mollie.com/hc/en-us/articles/210709969-How-do-I-create-an-account-)

You have created a Mollie account, and now have access to the API keys
you need to connect Mollie to your Gambio shop.

## Install Mollie

  - Create a Mollie account

  - Find out which Gambio version you're using so that you can download
    the correct Mollie module.

  - Install an FTP client such as Filezilla, Free FTP, Cyberduck, or
    WinSCP.

To install Mollie Payments for Gambio, follow the steps below.

Go to [Mollie-Gambio
releases](https://github.com/mollie/gambio/releases).

Find your Gambio version.

Download the Mollie file under Assets.

Extract the contents of the downloaded file and copy them to the root
directory of your Gambio shop web server , using your FTP client.

Go to Toolkit\> Cache in your Gambio dashboard and clear the following
caches:

  - module

  - output

  - text

Go to Modules\> Modules-Center in your Gambio dashboard.

Select Mollie from the list.

Click Install.

You have installed the Mollie plugin in your Gambio shop.

## Set up API keys

  - [Create a Mollie account](https://www.mollie.com/dashboard/signup)

  - Install the Mollie module

Mollie provides you with a set of [API
keys](https://help.mollie.com/hc/en-us/articles/360023732273-What-is-an-API-key-),
which it uses to identify and authenticate payment requests coming from
your Gambio shop.

  - **Test API key**: This key is available after setting up your Mollie
    account. Use it to simulate payment transactions that test your
    chosen payment methods and payment statuses.

  - **Live API key**: This key is available after Mollie has approved
    your account and is used to process real transactions.

To set up your API keys, follow the steps below.

Log in to your [Mollie
dashboard](https://www.mollie.com/dashboard/login?lang=en).

Go to Developers \> API keys.

Copy the API keys you see there.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Paste the API keys into their respective fields.

[Enable or disable test mode as
appropriate.](#UUID-c12982f1-e33c-c61d-cec0-8fe30d16f474)

Click Verify token to confirm that your API keys work.

Click Save changes.

Your are now connected with Mollie and can use Mollie payment methods in
your Gambio shop.

## Configure Mollie

### Enable Mollie payment methods

#### Introduction

#### Enable Apple Pay

##### About Apple Pay

All your customer needs to use Apple Pay with Mollie is a credit card,
an [Apple ID](https://support.apple.com/en-us/HT211687), and the Safari
web browser. After selecting Apple Pay, they verify their identity with
their Touch or Face ID, or Apple ID. Your customer's credit card details
are stored in their Apple account. Apple Pay takes care of the rest.
Read more on [Mollie Apple
Pay](https://www.mollie.com/en/payments/apple-pay).

##### Add Apple Pay to your checkout

Enable Apple Pay in your Mollie Dashboard under Settings \> Website
profiles \> Payment methods.

To install Apple Pay in your Gambio shop, follow the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to Apple Pay.

If you see Disabled in the Mollie status column, enable Apple Pay in
your Mollie Dashboard before you continue.

Click Install.

Apple Pay is now installed in your Gambio shopddd with the default
settings, and your customers can select it as their payment method.

##### Change Apple Pay display and behaviour

To configure Apple Pay settings for your Gambio shop, follow the steps
below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to Apple Pay and click Configure.

Click Edit and configure your settings.

<table>
<caption>Apple Pay settings</caption>
<thead>
<tr class="header">
<th style="text-align: left;"><p>Setting</p></th>
<th style="text-align: center;"><p>Default value</p></th>
<th style="text-align: left;"><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"><p>Logo</p></td>
<td style="text-align: center;"><p>Default logo imported from Mollie</p></td>
<td style="text-align: left;"><p>Upload the image to be displayed as the payment method logo on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Checkout name</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the payment method name to be displayed on your checkout page.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Checkout description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify additional information to be displayed for the payment method on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>API method</p></td>
<td style="text-align: center;"><p>Payments API</p></td>
<td style="text-align: left;"><p>Specify the Mollie API to be used for handling transactions in your web shop:</p>
<ul>
<li><p><a href="https://docs.mollie.com/reference/v2/payments-api/overview" id="UUID-6e90e2a7-1400-249a-a519-67f1721e7611_url_dev_payments_api">Payments API</a></p></li>
<li><p><a href="https://docs.mollie.com/reference/v2/orders-api/overview" id="UUID-6e90e2a7-1400-249a-a519-67f1721e7611_url_dev_order_api">Orders API</a></p></li>
</ul>
<div class="note">
<p>Klarna payment methods only support the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Allow payment to specific countries</p></td>
<td style="text-align: center;"><p>All countries supported</p></td>
<td style="text-align: left;"><p>Select the countries to be supported by the API method.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Days to expire</p></td>
<td style="text-align: center;"><p>28</p></td>
<td style="text-align: left;"><p>Specify the length of the order expiry period.</p>
<div class="note">
<p>This setting is only available when you use the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Transaction description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the value to be displayed in the payment details description of a transaction listed on the Transactions &gt; Payments page of your Mollie dashboard. The following variables are available:</p>
<ul>
<li><p>{orderNumber}</p></li>
<li><p>{storeName}</p></li>
<li><p>{customerFirstname}</p></li>
<li><p>{customerLastname}</p></li>
<li><p>{customerCompany}</p></li>
<li><p>{cartNumber}.</p></li>
</ul>
<div class="note">
<p>This setting is only available when you use the Payments API.</p>
</div></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Alias for orders overview</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify an alias that will be shown in the Product column the Orders overview page of your Gambio dashboard.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Surcharge</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify an additional charge for a payment transaction in the default currency. If this field is left empty, no surcharge will be added.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Sort order of display in checkout</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify the order in which payment methods are displayed in your checkout.</p>
<ul>
<li><p>The default sort order is the order in which payment methods are displayed in your Mollie dashboard.</p></li>
<li><p>The lowest value is displayed first on your checkout page.</p></li>
</ul></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Enable payment method</p></td>
<td style="text-align: center;"><p>On</p></td>
<td style="text-align: left;"><p>Specify whether the payment method should be displayed in your checkout.</p></td>
</tr>
</tbody>
</table>

Click Update to save your settings.

You now offer Mollie Apple Pay as a payment method on the checkout page
of your Gambio shop customised to look and behave the way you want.

#### Enable Bancontact

##### About Bancontact

Payments made with Bancontact are guaranteed and immediately confirmed.
This means that payments are final and can't be cancelled by customers.
What's more, Bancontact payments are protected using 3D-secure
technology. Bancontact also offers an app, which makes paying online
even easier. Read more on the [Mollie
Bancontact](https://www.mollie.com/en/payments/bancontact).

##### InstallBancontact

Make sure you enable Bancontact in your Mollie Dashboard under Settings
\> Website profiles \> Payment methods.

To install Bancontact in your Gambio shop, follow the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to Bancontact.

If you see Disabled in the Mollie status column, enable Bancontact in
your Mollie Dashboard before you continue.

Click Install.

You have installed Bancontact in your Gambio shop. It will be displayed
as a payment method in your checkout using default settings.

##### ConfigureBancontact

To configure the settings of your Mollie Bancontact payment method,
follow the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to Bancontact and click Configure.

Click Edit and configure your settings.

<table>
<caption>Apple Pay settings</caption>
<thead>
<tr class="header">
<th style="text-align: left;"><p>Setting</p></th>
<th style="text-align: center;"><p>Default value</p></th>
<th style="text-align: left;"><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"><p>Logo</p></td>
<td style="text-align: center;"><p>Default logo imported from Mollie</p></td>
<td style="text-align: left;"><p>Upload the image to be displayed as the payment method logo on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Checkout name</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the payment method name to be displayed on your checkout page.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Checkout description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify additional information to be displayed for the payment method on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>API method</p></td>
<td style="text-align: center;"><p>Payments API</p></td>
<td style="text-align: left;"><p>Specify the Mollie API to be used for handling transactions in your web shop:</p>
<ul>
<li><p><a href="https://docs.mollie.com/reference/v2/payments-api/overview" id="UUID-6621b732-fade-10dc-2bb9-01002ec416a6_url_dev_payments_api">Payments API</a></p></li>
<li><p><a href="https://docs.mollie.com/reference/v2/orders-api/overview" id="UUID-6621b732-fade-10dc-2bb9-01002ec416a6_url_dev_order_api">Orders API</a></p></li>
</ul>
<div class="note">
<p>Klarna payment methods only support the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Allow payment to specific countries</p></td>
<td style="text-align: center;"><p>All countries supported</p></td>
<td style="text-align: left;"><p>Select the countries to be supported by the API method.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Days to expire</p></td>
<td style="text-align: center;"><p>28</p></td>
<td style="text-align: left;"><p>Specify the length of the order expiry period.</p>
<div class="note">
<p>This setting is only available when you use the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Transaction description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the value to be displayed in the payment details description of a transaction listed on the Transactions &gt; Payments page of your Mollie dashboard. The following variables are available:</p>
<ul>
<li><p>{orderNumber}</p></li>
<li><p>{storeName}</p></li>
<li><p>{customerFirstname}</p></li>
<li><p>{customerLastname}</p></li>
<li><p>{customerCompany}</p></li>
<li><p>{cartNumber}.</p></li>
</ul>
<div class="note">
<p>This setting is only available when you use the Payments API.</p>
</div></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Alias for orders overview</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify an alias that will be shown in the Product column the Orders overview page of your Gambio dashboard.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Surcharge</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify an additional charge for a payment transaction in the default currency. If this field is left empty, no surcharge will be added.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Sort order of display in checkout</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify the order in which payment methods are displayed in your checkout.</p>
<ul>
<li><p>The default sort order is the order in which payment methods are displayed in your Mollie dashboard.</p></li>
<li><p>The lowest value is displayed first on your checkout page.</p></li>
</ul></td>
</tr>
</tbody>
</table>

If Bancontact isn't already activated, activate it using the Enable
payment method toggle.

Click Update to save your settings.

You now offer Mollie Bancontact as a payment method on the checkout page
of your Gambio shop.

#### Enable bank transfers

##### About bank transfers

When customers choose to pay through SEPA bank transfers, they receive
the payment details directly on their screen or through an e-mail.
Customers then log in to their own online banking environment and
transfer the payment from there, when it's convenient for them. Instead
of filling out the details by hand, Mollie offers QR-codes to make
paying even easier for your customers and to eliminate error. Should a
customer fill out the wrong bank details, Mollie offers automatic
refunds. Read more on the [Mollie bank
transfers](https://www.mollie.com/en/payments/bank-transfer).

##### Install bank transfers

Make sure you enable bank transfers in your Mollie Dashboard under
Settings \> Website profiles \> Payment methods.

To install bank transfers in your Gambio shop, follow the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to bank transfers.

If you see Disabled in the Mollie status column, enable bank transfers
in your Mollie Dashboard before you continue.

Click Install.

You have installed bank transfers in your Gambio shop. It will be
displayed as a payment method in your checkout using default settings.

##### Configure bank transfers

To configure the settings of your Mollie bank transfers payment method,
follow the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to bank transfers and click Configure.

Click Edit and configure your settings.

<table>
<caption>Apple Pay settings</caption>
<thead>
<tr class="header">
<th style="text-align: left;"><p>Setting</p></th>
<th style="text-align: center;"><p>Default value</p></th>
<th style="text-align: left;"><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"><p>Logo</p></td>
<td style="text-align: center;"><p>Default logo imported from Mollie</p></td>
<td style="text-align: left;"><p>Upload the image to be displayed as the payment method logo on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Checkout name</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the payment method name to be displayed on your checkout page.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Checkout description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify additional information to be displayed for the payment method on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>API method</p></td>
<td style="text-align: center;"><p>Payments API</p></td>
<td style="text-align: left;"><p>Specify the Mollie API to be used for handling transactions in your web shop:</p>
<ul>
<li><p><a href="https://docs.mollie.com/reference/v2/payments-api/overview" id="UUID-6eddd1f0-463b-4b93-2a67-ba5c04efca1d_url_dev_payments_api">Payments API</a></p></li>
<li><p><a href="https://docs.mollie.com/reference/v2/orders-api/overview" id="UUID-6eddd1f0-463b-4b93-2a67-ba5c04efca1d_url_dev_order_api">Orders API</a></p></li>
</ul>
<div class="note">
<p>Klarna payment methods only support the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Allow payment to specific countries</p></td>
<td style="text-align: center;"><p>All countries supported</p></td>
<td style="text-align: left;"><p>Select the countries to be supported by the API method.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Days to expire</p></td>
<td style="text-align: center;"><p>28</p></td>
<td style="text-align: left;"><p>Specify the length of the order expiry period.</p>
<div class="note">
<p>This setting is only available when you use the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Transaction description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the value to be displayed in the payment details description of a transaction listed on the Transactions &gt; Payments page of your Mollie dashboard. The following variables are available:</p>
<ul>
<li><p>{orderNumber}</p></li>
<li><p>{storeName}</p></li>
<li><p>{customerFirstname}</p></li>
<li><p>{customerLastname}</p></li>
<li><p>{customerCompany}</p></li>
<li><p>{cartNumber}.</p></li>
</ul>
<div class="note">
<p>This setting is only available when you use the Payments API.</p>
</div></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Alias for orders overview</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify an alias that will be shown in the Product column the Orders overview page of your Gambio dashboard.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Surcharge</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify an additional charge for a payment transaction in the default currency. If this field is left empty, no surcharge will be added.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Sort order of display in checkout</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify the order in which payment methods are displayed in your checkout.</p>
<ul>
<li><p>The default sort order is the order in which payment methods are displayed in your Mollie dashboard.</p></li>
<li><p>The lowest value is displayed first on your checkout page.</p></li>
</ul></td>
</tr>
</tbody>
</table>

If bank transfers aren't already activated, activate it using the Enable
payment method toggle.

Click Update to save your settings.

You now offer Mollie bank transfers as a payment method on the checkout
page of your Gambio shop.

#### Enable Belfius

##### About the Belfius Pay Button

If customers choose to pay using the Belfius Pay Button, they can pay
through the Belfius smartphone app or through Belfius Direct Net, an
online banking environment. If customers opt for the app, they first
scan a QR-code and then, with payment details already filled in, they
authorise the payment through the app,. If they opt for Belfius Direct
Net, they use a card reader to confirm payment. Following payment,
merchants can process orders immediately because payment is guaranteed.
Read more on the [Mollie Belfius Pay
Button](https://www.mollie.com/en/payments/belfius).

##### Install Belfius Pay Button

Make sure you enable Belfius Pay Button in your Mollie Dashboard under
Settings \> Website profiles \> Payment methods.

To install Belfius Pay Button in your Gambio shop, follow the steps
below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to Belfius Pay Button.

If you see Disabled in the Mollie status column, enable Belfius Pay
Button in your Mollie Dashboard before you continue.

Click Install.

You have installed Belfius Pay Button in your Gambio shop. It will be
displayed as a payment method in your checkout using default settings.

##### Configure the Belfius Pay Button

To configure the settings of your Mollie Belfius Pay Button payment
method, follow the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to Belfius Pay Button and click Configure.

Click Edit and configure your settings.

<table>
<caption>Apple Pay settings</caption>
<thead>
<tr class="header">
<th style="text-align: left;"><p>Setting</p></th>
<th style="text-align: center;"><p>Default value</p></th>
<th style="text-align: left;"><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"><p>Logo</p></td>
<td style="text-align: center;"><p>Default logo imported from Mollie</p></td>
<td style="text-align: left;"><p>Upload the image to be displayed as the payment method logo on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Checkout name</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the payment method name to be displayed on your checkout page.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Checkout description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify additional information to be displayed for the payment method on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>API method</p></td>
<td style="text-align: center;"><p>Payments API</p></td>
<td style="text-align: left;"><p>Specify the Mollie API to be used for handling transactions in your web shop:</p>
<ul>
<li><p><a href="https://docs.mollie.com/reference/v2/payments-api/overview" id="UUID-51355f76-cb96-6b0f-57ae-5dfc2d314d6e_url_dev_payments_api">Payments API</a></p></li>
<li><p><a href="https://docs.mollie.com/reference/v2/orders-api/overview" id="UUID-51355f76-cb96-6b0f-57ae-5dfc2d314d6e_url_dev_order_api">Orders API</a></p></li>
</ul>
<div class="note">
<p>Klarna payment methods only support the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Allow payment to specific countries</p></td>
<td style="text-align: center;"><p>All countries supported</p></td>
<td style="text-align: left;"><p>Select the countries to be supported by the API method.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Days to expire</p></td>
<td style="text-align: center;"><p>28</p></td>
<td style="text-align: left;"><p>Specify the length of the order expiry period.</p>
<div class="note">
<p>This setting is only available when you use the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Transaction description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the value to be displayed in the payment details description of a transaction listed on the Transactions &gt; Payments page of your Mollie dashboard. The following variables are available:</p>
<ul>
<li><p>{orderNumber}</p></li>
<li><p>{storeName}</p></li>
<li><p>{customerFirstname}</p></li>
<li><p>{customerLastname}</p></li>
<li><p>{customerCompany}</p></li>
<li><p>{cartNumber}.</p></li>
</ul>
<div class="note">
<p>This setting is only available when you use the Payments API.</p>
</div></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Alias for orders overview</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify an alias that will be shown in the Product column the Orders overview page of your Gambio dashboard.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Surcharge</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify an additional charge for a payment transaction in the default currency. If this field is left empty, no surcharge will be added.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Sort order of display in checkout</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify the order in which payment methods are displayed in your checkout.</p>
<ul>
<li><p>The default sort order is the order in which payment methods are displayed in your Mollie dashboard.</p></li>
<li><p>The lowest value is displayed first on your checkout page.</p></li>
</ul></td>
</tr>
</tbody>
</table>

If the Belfius Pay Button isn't already activated, activate it using the
Enable payment method toggle.

Click Update to save your settings.

You now offer the Mollie Belfius Pay Button as a payment method on the
checkout page of your Gambio shop.

#### Enable credit cards

##### About credit cards

All your customer needs to use credit cards with Mollie is a credit
card, an [Apple ID](https://support.apple.com/en-us/HT211687), and the
Safari web browser. After they select credit cards as their payment
method, all they have to do is verify their identity with their Touch or
Face ID, or their Apple ID. Your customer's credit card details are
stored in their Apple account. credit cards takes care of the rest. Read
more on the [Mollie credit
cards](https://www.mollie.com/en/payments/credit-card).

##### Install credit cards

Make sure you enable credit cards in your Mollie Dashboard under
Settings \> Website profiles \> Payment methods.

To install credit cards in your Gambio shop, follow the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to credit cards.

If you see Disabled in the Mollie status column, enable credit cards in
your Mollie Dashboard before you continue.

Click Install.

You have installed credit cards in your Gambio shop. It will be
displayed as a payment method in your checkout using default settings.

##### Configure credit cards

To configure the settings of your Mollie credit cards payment method,
follow the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to credit cards and click Configure.

Click Edit and configure your settings.

<table>
<caption>Apple Pay settings</caption>
<thead>
<tr class="header">
<th style="text-align: left;"><p>Setting</p></th>
<th style="text-align: center;"><p>Default value</p></th>
<th style="text-align: left;"><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"><p>Logo</p></td>
<td style="text-align: center;"><p>Default logo imported from Mollie</p></td>
<td style="text-align: left;"><p>Upload the image to be displayed as the payment method logo on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Checkout name</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the payment method name to be displayed on your checkout page.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Checkout description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify additional information to be displayed for the payment method on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>API method</p></td>
<td style="text-align: center;"><p>Payments API</p></td>
<td style="text-align: left;"><p>Specify the Mollie API to be used for handling transactions in your web shop:</p>
<ul>
<li><p><a href="https://docs.mollie.com/reference/v2/payments-api/overview" id="UUID-1ce03ddb-eb74-7772-af6e-36933d0c623f_url_dev_payments_api">Payments API</a></p></li>
<li><p><a href="https://docs.mollie.com/reference/v2/orders-api/overview" id="UUID-1ce03ddb-eb74-7772-af6e-36933d0c623f_url_dev_order_api">Orders API</a></p></li>
</ul>
<div class="note">
<p>Klarna payment methods only support the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Allow payment to specific countries</p></td>
<td style="text-align: center;"><p>All countries supported</p></td>
<td style="text-align: left;"><p>Select the countries to be supported by the API method.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Days to expire</p></td>
<td style="text-align: center;"><p>28</p></td>
<td style="text-align: left;"><p>Specify the length of the order expiry period.</p>
<div class="note">
<p>This setting is only available when you use the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Transaction description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the value to be displayed in the payment details description of a transaction listed on the Transactions &gt; Payments page of your Mollie dashboard. The following variables are available:</p>
<ul>
<li><p>{orderNumber}</p></li>
<li><p>{storeName}</p></li>
<li><p>{customerFirstname}</p></li>
<li><p>{customerLastname}</p></li>
<li><p>{customerCompany}</p></li>
<li><p>{cartNumber}.</p></li>
</ul>
<div class="note">
<p>This setting is only available when you use the Payments API.</p>
</div></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Alias for orders overview</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify an alias that will be shown in the Product column the Orders overview page of your Gambio dashboard.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Surcharge</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify an additional charge for a payment transaction in the default currency. If this field is left empty, no surcharge will be added.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Sort order of display in checkout</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify the order in which payment methods are displayed in your checkout.</p>
<ul>
<li><p>The default sort order is the order in which payment methods are displayed in your Mollie dashboard.</p></li>
<li><p>The lowest value is displayed first on your checkout page.</p></li>
</ul></td>
</tr>
</tbody>
</table>

If credit cards isn't already activated, activate it using the Enable
payment method toggle.

Click Update to save your settings.

You now offer Mollie credit cards as a payment method on the checkout
page of your Gambio shop.

#### Enable EPS

##### About EPS

With EPS, your customer selects their bank from a list of participating
banks, after which they log in to its online banking environment to
verify that the payment details are correct and to authorise payment.
Following authorisation, they receive confirmation and their order is
dispatched. Read more on the [Mollie
EPS](https://www.mollie.com/en/payments/eps).

##### Install EPS

Make sure you enable EPS in your Mollie Dashboard under Settings \>
Website profiles \> Payment methods.

To install EPS in your Gambio shop, follow the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to EPS.

If you see Disabled in the Mollie status column, enable EPS in your
Mollie Dashboard before you continue.

Click Install.

You have installed EPS in your Gambio shop. It will be displayed as a
payment method in your checkout using default settings.

##### Configure EPS

To configure the settings of your Mollie EPS payment method, follow the
steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to EPS and click Configure.

Click Edit and configure your settings.

<table>
<caption>Apple Pay settings</caption>
<thead>
<tr class="header">
<th style="text-align: left;"><p>Setting</p></th>
<th style="text-align: center;"><p>Default value</p></th>
<th style="text-align: left;"><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"><p>Logo</p></td>
<td style="text-align: center;"><p>Default logo imported from Mollie</p></td>
<td style="text-align: left;"><p>Upload the image to be displayed as the payment method logo on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Checkout name</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the payment method name to be displayed on your checkout page.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Checkout description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify additional information to be displayed for the payment method on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>API method</p></td>
<td style="text-align: center;"><p>Payments API</p></td>
<td style="text-align: left;"><p>Specify the Mollie API to be used for handling transactions in your web shop:</p>
<ul>
<li><p><a href="https://docs.mollie.com/reference/v2/payments-api/overview" id="UUID-d4869a54-6e2f-f9b8-3797-1eb82e7e49c4_url_dev_payments_api">Payments API</a></p></li>
<li><p><a href="https://docs.mollie.com/reference/v2/orders-api/overview" id="UUID-d4869a54-6e2f-f9b8-3797-1eb82e7e49c4_url_dev_order_api">Orders API</a></p></li>
</ul>
<div class="note">
<p>Klarna payment methods only support the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Allow payment to specific countries</p></td>
<td style="text-align: center;"><p>All countries supported</p></td>
<td style="text-align: left;"><p>Select the countries to be supported by the API method.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Days to expire</p></td>
<td style="text-align: center;"><p>28</p></td>
<td style="text-align: left;"><p>Specify the length of the order expiry period.</p>
<div class="note">
<p>This setting is only available when you use the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Transaction description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the value to be displayed in the payment details description of a transaction listed on the Transactions &gt; Payments page of your Mollie dashboard. The following variables are available:</p>
<ul>
<li><p>{orderNumber}</p></li>
<li><p>{storeName}</p></li>
<li><p>{customerFirstname}</p></li>
<li><p>{customerLastname}</p></li>
<li><p>{customerCompany}</p></li>
<li><p>{cartNumber}.</p></li>
</ul>
<div class="note">
<p>This setting is only available when you use the Payments API.</p>
</div></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Alias for orders overview</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify an alias that will be shown in the Product column the Orders overview page of your Gambio dashboard.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Surcharge</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify an additional charge for a payment transaction in the default currency. If this field is left empty, no surcharge will be added.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Sort order of display in checkout</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify the order in which payment methods are displayed in your checkout.</p>
<ul>
<li><p>The default sort order is the order in which payment methods are displayed in your Mollie dashboard.</p></li>
<li><p>The lowest value is displayed first on your checkout page.</p></li>
</ul></td>
</tr>
</tbody>
</table>

If EPS isn't already activated, activate it using the Enable payment
method toggle.

Click Update to save your settings.

You now offer Mollie EPS as a payment method on the checkout page of
your Gambio shop.

#### Enable Giropay

##### About Giropay

With Giropay, your customer selects their bank from a list of
participating banks, after which they log in to its online banking
environment to verify that the payment details are correct and to
authorise payment. Following authorisation, they receive confirmation
and their order is dispatched. Read more on the [Mollie
Giropay](https://www.mollie.com/en/payments/giropay).

##### Install Giropay

Make sure you enable Giropay in your Mollie Dashboard under Settings \>
Website profiles \> Payment methods.

To install Giropay in your Gambio shop, follow the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to Giropay.

If you see Disabled in the Mollie status column, enable Giropay in your
Mollie Dashboard before you continue.

Click Install.

You have installed Giropay in your Gambio shop. It will be displayed as
a payment method in your checkout using default settings.

##### Configure Giropay

To configure the settings of your Mollie Giropay payment method, follow
the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to Giropay and click Configure.

Click Edit and configure your settings.

<table>
<caption>Apple Pay settings</caption>
<thead>
<tr class="header">
<th style="text-align: left;"><p>Setting</p></th>
<th style="text-align: center;"><p>Default value</p></th>
<th style="text-align: left;"><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"><p>Logo</p></td>
<td style="text-align: center;"><p>Default logo imported from Mollie</p></td>
<td style="text-align: left;"><p>Upload the image to be displayed as the payment method logo on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Checkout name</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the payment method name to be displayed on your checkout page.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Checkout description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify additional information to be displayed for the payment method on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>API method</p></td>
<td style="text-align: center;"><p>Payments API</p></td>
<td style="text-align: left;"><p>Specify the Mollie API to be used for handling transactions in your web shop:</p>
<ul>
<li><p><a href="https://docs.mollie.com/reference/v2/payments-api/overview" id="UUID-330591e7-0b08-25ac-bfe1-389b6299c168_url_dev_payments_api">Payments API</a></p></li>
<li><p><a href="https://docs.mollie.com/reference/v2/orders-api/overview" id="UUID-330591e7-0b08-25ac-bfe1-389b6299c168_url_dev_order_api">Orders API</a></p></li>
</ul>
<div class="note">
<p>Klarna payment methods only support the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Allow payment to specific countries</p></td>
<td style="text-align: center;"><p>All countries supported</p></td>
<td style="text-align: left;"><p>Select the countries to be supported by the API method.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Days to expire</p></td>
<td style="text-align: center;"><p>28</p></td>
<td style="text-align: left;"><p>Specify the length of the order expiry period.</p>
<div class="note">
<p>This setting is only available when you use the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Transaction description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the value to be displayed in the payment details description of a transaction listed on the Transactions &gt; Payments page of your Mollie dashboard. The following variables are available:</p>
<ul>
<li><p>{orderNumber}</p></li>
<li><p>{storeName}</p></li>
<li><p>{customerFirstname}</p></li>
<li><p>{customerLastname}</p></li>
<li><p>{customerCompany}</p></li>
<li><p>{cartNumber}.</p></li>
</ul>
<div class="note">
<p>This setting is only available when you use the Payments API.</p>
</div></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Alias for orders overview</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify an alias that will be shown in the Product column the Orders overview page of your Gambio dashboard.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Surcharge</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify an additional charge for a payment transaction in the default currency. If this field is left empty, no surcharge will be added.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Sort order of display in checkout</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify the order in which payment methods are displayed in your checkout.</p>
<ul>
<li><p>The default sort order is the order in which payment methods are displayed in your Mollie dashboard.</p></li>
<li><p>The lowest value is displayed first on your checkout page.</p></li>
</ul></td>
</tr>
</tbody>
</table>

If Giropay isn't already activated, activate it using the Enable payment
method toggle.

Click Update to save your settings.

You now offer Mollie Giropay as a payment method on the checkout page of
your Gambio shop.

#### Enable iDEAL

##### About iDEAL

Customers pay using the online environment of their own bank.
Transaction security is guaranteed by the bank concerned. On checking
out, customers select the iDEAL payment method, followed by their bank.
They are then forwarded to the bank's online environment and asked to
log in. The amount to be transferred and further payment details will
have already been filled in for them and they only need to authorise
payment. The bank then immediately confirms the payment and customers
are returned to your web shop. You can process the order immediately
because payment is guaranteed. Read more on the [Mollie iDEAL
page](#topic-9961).

##### Install iDEAL

Make sure you enable iDEAL in your Mollie Dashboard under Settings \>
Website profiles \> Payment methods.

To install iDEAL in your Gambio shop, follow the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to iDEAL.

If you see Disabled in the Mollie status column, enable iDEAL in your
Mollie Dashboard before you continue.

Click Install.

You have installed iDEAL in your Gambio shop. It will be displayed as a
payment method in your checkout using default settings.

##### Configure iDEAL

To configure the settings of your Mollie iDEAL payment method, follow
the steps below.

Log in to your Gambio shop and go to Modules\> Modules-Center

Select Mollie from the list of modules and click Edit.

Scroll down to iDEAL and click Configure.

Click Edit and configure your settings.

<table>
<caption>Apple Pay settings</caption>
<thead>
<tr class="header">
<th style="text-align: left;"><p>Setting</p></th>
<th style="text-align: center;"><p>Default value</p></th>
<th style="text-align: left;"><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"><p>Logo</p></td>
<td style="text-align: center;"><p>Default logo imported from Mollie</p></td>
<td style="text-align: left;"><p>Upload the image to be displayed as the payment method logo on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Checkout name</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the payment method name to be displayed on your checkout page.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Checkout description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify additional information to be displayed for the payment method on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>API method</p></td>
<td style="text-align: center;"><p>Payments API</p></td>
<td style="text-align: left;"><p>Specify the Mollie API to be used for handling transactions in your web shop:</p>
<ul>
<li><p><a href="https://docs.mollie.com/reference/v2/payments-api/overview" id="UUID-8e6b33b4-3e18-c92f-8179-a4dc23758f31_url_dev_payments_api">Payments API</a></p></li>
<li><p><a href="https://docs.mollie.com/reference/v2/orders-api/overview" id="UUID-8e6b33b4-3e18-c92f-8179-a4dc23758f31_url_dev_order_api">Orders API</a></p></li>
</ul>
<div class="note">
<p>Klarna payment methods only support the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Allow payment to specific countries</p></td>
<td style="text-align: center;"><p>All countries supported</p></td>
<td style="text-align: left;"><p>Select the countries to be supported by the API method.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Days to expire</p></td>
<td style="text-align: center;"><p>28</p></td>
<td style="text-align: left;"><p>Specify the length of the order expiry period.</p>
<div class="note">
<p>This setting is only available when you use the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Transaction description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the value to be displayed in the payment details description of a transaction listed on the Transactions &gt; Payments page of your Mollie dashboard. The following variables are available:</p>
<ul>
<li><p>{orderNumber}</p></li>
<li><p>{storeName}</p></li>
<li><p>{customerFirstname}</p></li>
<li><p>{customerLastname}</p></li>
<li><p>{customerCompany}</p></li>
<li><p>{cartNumber}.</p></li>
</ul>
<div class="note">
<p>This setting is only available when you use the Payments API.</p>
</div></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Alias for orders overview</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify an alias that will be shown in the Product column the Orders overview page of your Gambio dashboard.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Surcharge</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify an additional charge for a payment transaction in the default currency. If this field is left empty, no surcharge will be added.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Sort order of display in checkout</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify the order in which payment methods are displayed in your checkout.</p>
<ul>
<li><p>The default sort order is the order in which payment methods are displayed in your Mollie dashboard.</p></li>
<li><p>The lowest value is displayed first on your checkout page.</p></li>
</ul></td>
</tr>
</tbody>
</table>

If iDEAL isn't already activated, activate it using the Enable payment
method toggle.

Click Update to save your settings.

You now offer Mollie iDEAL as a payment method on the checkout page of
your Gambio shop.

#### Enable the KBC/CBC Payment Button

##### About the KBC/CBC Payment Button

If customers choose to pay using the KBC/CBC Payment Button, they first
select either KBC or CBC and are then forwarded to their own, familiar
online banking environment, where the payment details are already filled
in. They can choose between authorising the payment with a card reader
or by scanning a QR code with the KBC/CBC smartphone app. Once
authorised, payment is guaranteed. Read more on the [Mollie KBC Payment
Button](https://www.mollie.com/en/payments/kbc-cbc).

##### Install the KBC/CBC Payment Button

Make sure you enable the KBC/CBC Payment Button in your Mollie Dashboard
under Settings \> Website profiles \> Payment methods.

To install the KBC/CBC Payment Button in your Gambio shop, follow the
steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to the KBC/CBC Payment Button.

If you see Disabled in the Mollie status column, enable KBC/CBC Payment
Button in your Mollie Dashboard before you continue.

Click Install.

You have installed the KBC/CBC Payment Button in your Gambio shop. It
will be displayed as a payment method in your checkout using default
settings.

##### Configure the KBC/CBC Payment Button

To configure the settings of your Mollie KBC/CBC Payment Button, follow
the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to KBC/CBC Payment Button and click Configure.

Click Edit and configure your settings.

<table>
<caption>Apple Pay settings</caption>
<thead>
<tr class="header">
<th style="text-align: left;"><p>Setting</p></th>
<th style="text-align: center;"><p>Default value</p></th>
<th style="text-align: left;"><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"><p>Logo</p></td>
<td style="text-align: center;"><p>Default logo imported from Mollie</p></td>
<td style="text-align: left;"><p>Upload the image to be displayed as the payment method logo on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Checkout name</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the payment method name to be displayed on your checkout page.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Checkout description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify additional information to be displayed for the payment method on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>API method</p></td>
<td style="text-align: center;"><p>Payments API</p></td>
<td style="text-align: left;"><p>Specify the Mollie API to be used for handling transactions in your web shop:</p>
<ul>
<li><p><a href="https://docs.mollie.com/reference/v2/payments-api/overview" id="UUID-3d405709-2872-535c-5cb6-9328727ba7b4_url_dev_payments_api">Payments API</a></p></li>
<li><p><a href="https://docs.mollie.com/reference/v2/orders-api/overview" id="UUID-3d405709-2872-535c-5cb6-9328727ba7b4_url_dev_order_api">Orders API</a></p></li>
</ul>
<div class="note">
<p>Klarna payment methods only support the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Allow payment to specific countries</p></td>
<td style="text-align: center;"><p>All countries supported</p></td>
<td style="text-align: left;"><p>Select the countries to be supported by the API method.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Days to expire</p></td>
<td style="text-align: center;"><p>28</p></td>
<td style="text-align: left;"><p>Specify the length of the order expiry period.</p>
<div class="note">
<p>This setting is only available when you use the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Transaction description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the value to be displayed in the payment details description of a transaction listed on the Transactions &gt; Payments page of your Mollie dashboard. The following variables are available:</p>
<ul>
<li><p>{orderNumber}</p></li>
<li><p>{storeName}</p></li>
<li><p>{customerFirstname}</p></li>
<li><p>{customerLastname}</p></li>
<li><p>{customerCompany}</p></li>
<li><p>{cartNumber}.</p></li>
</ul>
<div class="note">
<p>This setting is only available when you use the Payments API.</p>
</div></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Alias for orders overview</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify an alias that will be shown in the Product column the Orders overview page of your Gambio dashboard.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Surcharge</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify an additional charge for a payment transaction in the default currency. If this field is left empty, no surcharge will be added.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Sort order of display in checkout</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify the order in which payment methods are displayed in your checkout.</p>
<ul>
<li><p>The default sort order is the order in which payment methods are displayed in your Mollie dashboard.</p></li>
<li><p>The lowest value is displayed first on your checkout page.</p></li>
</ul></td>
</tr>
</tbody>
</table>

If the KBC/CBC Payment Button isn't already activated, activate it using
the Enable payment method toggle.

Click Update to save your settings.

You now offer the Mollie KBC/CBC Payment Button as a payment method on
the checkout page of your Gambio shop.

#### Enable Klarna Pay Now

##### About Klarna Pay Now

At checkout, customers select Klarna Pay Now and are redirected to the
Klarna portal where, after logging in, they can choose their preferred
payment method, either a bank transfer or a direct debit. New customers
are given an opportunity to create a Klarna account during the checkout
process. Read more on the [Mollie Klarna Pay
Now](https://www.mollie.com/en/payments/klarna-pay-now).

##### Install Klarna Pay Now

Make sure you enable Klarna Pay Now in your Mollie Dashboard under
Settings \> Website profiles \> Payment methods.

To install Klarna Pay Now in your Gambio shop, follow the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to Klarna Pay Now.

If you see Disabled in the Mollie status column, enable Klarna Pay Now
in your Mollie Dashboard before you continue.

Click Install.

You have installed Klarna Pay Now in your Gambio shop. It will be
displayed as a payment method in your checkout using default settings.

##### Configure Klarna Pay Now

To configure the settings of your Mollie Klarna Pay Now payment method,
follow the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to Klarna Pay Now and click Configure.

Click Edit and configure your settings.

<table>
<caption>Apple Pay settings</caption>
<thead>
<tr class="header">
<th style="text-align: left;"><p>Setting</p></th>
<th style="text-align: center;"><p>Default value</p></th>
<th style="text-align: left;"><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"><p>Logo</p></td>
<td style="text-align: center;"><p>Default logo imported from Mollie</p></td>
<td style="text-align: left;"><p>Upload the image to be displayed as the payment method logo on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Checkout name</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the payment method name to be displayed on your checkout page.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Checkout description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify additional information to be displayed for the payment method on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>API method</p></td>
<td style="text-align: center;"><p>Payments API</p></td>
<td style="text-align: left;"><p>Specify the Mollie API to be used for handling transactions in your web shop:</p>
<ul>
<li><p><a href="https://docs.mollie.com/reference/v2/payments-api/overview" id="UUID-10e4921f-47a9-ea3c-d552-950acd0634c5_url_dev_payments_api">Payments API</a></p></li>
<li><p><a href="https://docs.mollie.com/reference/v2/orders-api/overview" id="UUID-10e4921f-47a9-ea3c-d552-950acd0634c5_url_dev_order_api">Orders API</a></p></li>
</ul>
<div class="note">
<p>Klarna payment methods only support the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Allow payment to specific countries</p></td>
<td style="text-align: center;"><p>All countries supported</p></td>
<td style="text-align: left;"><p>Select the countries to be supported by the API method.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Days to expire</p></td>
<td style="text-align: center;"><p>28</p></td>
<td style="text-align: left;"><p>Specify the length of the order expiry period.</p>
<div class="note">
<p>This setting is only available when you use the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Transaction description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the value to be displayed in the payment details description of a transaction listed on the Transactions &gt; Payments page of your Mollie dashboard. The following variables are available:</p>
<ul>
<li><p>{orderNumber}</p></li>
<li><p>{storeName}</p></li>
<li><p>{customerFirstname}</p></li>
<li><p>{customerLastname}</p></li>
<li><p>{customerCompany}</p></li>
<li><p>{cartNumber}.</p></li>
</ul>
<div class="note">
<p>This setting is only available when you use the Payments API.</p>
</div></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Alias for orders overview</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify an alias that will be shown in the Product column the Orders overview page of your Gambio dashboard.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Surcharge</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify an additional charge for a payment transaction in the default currency. If this field is left empty, no surcharge will be added.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Sort order of display in checkout</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify the order in which payment methods are displayed in your checkout.</p>
<ul>
<li><p>The default sort order is the order in which payment methods are displayed in your Mollie dashboard.</p></li>
<li><p>The lowest value is displayed first on your checkout page.</p></li>
</ul></td>
</tr>
</tbody>
</table>

If Klarna Pay Now isn't already activated, activate it using the Enable
payment method toggle.

Click Update to save your settings.

You now offer Mollie Klarna Pay Now as a payment method on the checkout
page of your Gambio shop.

#### Enable Klarna Pay Later

##### About Klarna Pay Later

On checking out, customers select Klarna Pay Later as their payment
method. Customers using Klarna for the first time fill out their email
address and date of birth. Returning customers may also be asked to fill
out their phone number and date of birth. After submitting an order,
customers receive an email with a payment link. Clicking the link brings
them to the Klarna consumer portal where they pay with their preferred
payment method. Read more on the [Mollie Klarna Pay
Later](https://www.mollie.com/en/payments/klarna-pay-later).

##### Install Klarna Pay Later

Make sure you enable Klarna Pay Later in your Mollie Dashboard under
Settings \> Website profiles \> Payment methods.

To install Klarna Pay Later in your Gambio shop, follow the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to Klarna Pay Later.

If you see Disabled in the Mollie status column, enable Klarna Pay Later
in your Mollie Dashboard before you continue.

Click Install.

You have installed Klarna Pay Later in your Gambio shop. It will be
displayed as a payment method in your checkout using default settings.

##### Configure Klarna Pay Later

To configure the settings of your Mollie Klarna Pay Later payment
method, follow the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to Klarna Pay Later and click Configure.

Click Edit and configure your settings.

<table>
<caption>Apple Pay settings</caption>
<thead>
<tr class="header">
<th style="text-align: left;"><p>Setting</p></th>
<th style="text-align: center;"><p>Default value</p></th>
<th style="text-align: left;"><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"><p>Logo</p></td>
<td style="text-align: center;"><p>Default logo imported from Mollie</p></td>
<td style="text-align: left;"><p>Upload the image to be displayed as the payment method logo on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Checkout name</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the payment method name to be displayed on your checkout page.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Checkout description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify additional information to be displayed for the payment method on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>API method</p></td>
<td style="text-align: center;"><p>Payments API</p></td>
<td style="text-align: left;"><p>Specify the Mollie API to be used for handling transactions in your web shop:</p>
<ul>
<li><p><a href="https://docs.mollie.com/reference/v2/payments-api/overview" id="UUID-7fd6b112-3729-9b29-65e2-d5b372c20d25_url_dev_payments_api">Payments API</a></p></li>
<li><p><a href="https://docs.mollie.com/reference/v2/orders-api/overview" id="UUID-7fd6b112-3729-9b29-65e2-d5b372c20d25_url_dev_order_api">Orders API</a></p></li>
</ul>
<div class="note">
<p>Klarna payment methods only support the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Allow payment to specific countries</p></td>
<td style="text-align: center;"><p>All countries supported</p></td>
<td style="text-align: left;"><p>Select the countries to be supported by the API method.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Days to expire</p></td>
<td style="text-align: center;"><p>28</p></td>
<td style="text-align: left;"><p>Specify the length of the order expiry period.</p>
<div class="note">
<p>This setting is only available when you use the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Transaction description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the value to be displayed in the payment details description of a transaction listed on the Transactions &gt; Payments page of your Mollie dashboard. The following variables are available:</p>
<ul>
<li><p>{orderNumber}</p></li>
<li><p>{storeName}</p></li>
<li><p>{customerFirstname}</p></li>
<li><p>{customerLastname}</p></li>
<li><p>{customerCompany}</p></li>
<li><p>{cartNumber}.</p></li>
</ul>
<div class="note">
<p>This setting is only available when you use the Payments API.</p>
</div></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Alias for orders overview</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify an alias that will be shown in the Product column the Orders overview page of your Gambio dashboard.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Surcharge</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify an additional charge for a payment transaction in the default currency. If this field is left empty, no surcharge will be added.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Sort order of display in checkout</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify the order in which payment methods are displayed in your checkout.</p>
<ul>
<li><p>The default sort order is the order in which payment methods are displayed in your Mollie dashboard.</p></li>
<li><p>The lowest value is displayed first on your checkout page.</p></li>
</ul></td>
</tr>
</tbody>
</table>

If Klarna Pay Later isn't already activated, activate it using the
Enable payment method toggle.

Click Update to save your settings.

You now offer Mollie Klarna Pay Later as a payment method on the
checkout page of your Gambio shop.

#### Enable Klarna Slice It

##### About Klarna Slice It

Klarna does the affordability check for you when a customer signs up for
Klarna Slice It. On checking out, a signed up customer simply selects
'Slice it' as the payment method, after which they pay by simply filling
out their email address or phone number and date of birth. Customers who
are new to Klarna Slice It are given an opportunity to sign up during
the checkout process. After submitting orders, customer receive an email
with a payment link, and the order amount is added to the total balance
of their Klarna account. Customers can pay with their preferred payment
method through the Klarna consumer portal, or in the Klarna app. Read
more on the [Mollie Klarna Slice
It](https://www.mollie.com/en/payments/klarna-slice-it).

##### Install Klarna Slice It

Make sure you enable Klarna Slice It in your Mollie Dashboard under
Settings \> Website profiles \> Payment methods.

To install Klarna Slice It in your Gambio shop, follow the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to Klarna Slice It.

If you see Disabled in the Mollie status column, enable Klarna Slice It
in your Mollie Dashboard before you continue.

Click Install.

You have installed Klarna Slice It in your Gambio shop. It will be
displayed as a payment method in your checkout using default settings.

##### Configure Klarna Slice It

To configure the settings of your Mollie Klarna Slice It payment method,
follow the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to Klarna Slice It and click Configure.

Click Edit and configure your settings.

<table>
<caption>Apple Pay settings</caption>
<thead>
<tr class="header">
<th style="text-align: left;"><p>Setting</p></th>
<th style="text-align: center;"><p>Default value</p></th>
<th style="text-align: left;"><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"><p>Logo</p></td>
<td style="text-align: center;"><p>Default logo imported from Mollie</p></td>
<td style="text-align: left;"><p>Upload the image to be displayed as the payment method logo on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Checkout name</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the payment method name to be displayed on your checkout page.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Checkout description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify additional information to be displayed for the payment method on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>API method</p></td>
<td style="text-align: center;"><p>Payments API</p></td>
<td style="text-align: left;"><p>Specify the Mollie API to be used for handling transactions in your web shop:</p>
<ul>
<li><p><a href="https://docs.mollie.com/reference/v2/payments-api/overview" id="UUID-43f55aba-aeef-b3e8-2a0a-fadba8a5b8af_url_dev_payments_api">Payments API</a></p></li>
<li><p><a href="https://docs.mollie.com/reference/v2/orders-api/overview" id="UUID-43f55aba-aeef-b3e8-2a0a-fadba8a5b8af_url_dev_order_api">Orders API</a></p></li>
</ul>
<div class="note">
<p>Klarna payment methods only support the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Allow payment to specific countries</p></td>
<td style="text-align: center;"><p>All countries supported</p></td>
<td style="text-align: left;"><p>Select the countries to be supported by the API method.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Days to expire</p></td>
<td style="text-align: center;"><p>28</p></td>
<td style="text-align: left;"><p>Specify the length of the order expiry period.</p>
<div class="note">
<p>This setting is only available when you use the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Transaction description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the value to be displayed in the payment details description of a transaction listed on the Transactions &gt; Payments page of your Mollie dashboard. The following variables are available:</p>
<ul>
<li><p>{orderNumber}</p></li>
<li><p>{storeName}</p></li>
<li><p>{customerFirstname}</p></li>
<li><p>{customerLastname}</p></li>
<li><p>{customerCompany}</p></li>
<li><p>{cartNumber}.</p></li>
</ul>
<div class="note">
<p>This setting is only available when you use the Payments API.</p>
</div></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Alias for orders overview</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify an alias that will be shown in the Product column the Orders overview page of your Gambio dashboard.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Surcharge</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify an additional charge for a payment transaction in the default currency. If this field is left empty, no surcharge will be added.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Sort order of display in checkout</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify the order in which payment methods are displayed in your checkout.</p>
<ul>
<li><p>The default sort order is the order in which payment methods are displayed in your Mollie dashboard.</p></li>
<li><p>The lowest value is displayed first on your checkout page.</p></li>
</ul></td>
</tr>
</tbody>
</table>

If Klarna Slice It isn't already activated, activate it using the Enable
payment method toggle.

Click Update to save your settings.

You now offer Mollie Klarna Slice It as a payment method on the checkout
page of your Gambio shop.

#### Enable Paypal

##### About PayPal

A PayPal business account is required to receive payments through
PayPal. This account can then be easily connected to a Mollie account.
When customers choose PayPal as their payment method online, they're
forwarded to the PayPal payment page, where they log in to their PayPal
account. Here, they choose one of the payment options linked to their
PayPal account and authorise the payment. Merchants receive instant
feedback from Mollie when the status of the payment is known. The amount
will be added directly to your PayPal account. From there, you can
transfer it to your bank account. Read more on the [Mollie
PayPal](https://www.mollie.com/en/payments/paypal).

##### Install PayPal

Make sure you enable PayPal in your Mollie Dashboard under Settings \>
Website profiles \> Payment methods.

To install PayPal in your Gambio shop, follow the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to PayPal.

If you see Disabled in the Mollie status column, enable PayPal in your
Mollie Dashboard before you continue.

Click Install.

You have installed PayPal in your Gambio shop. It will be displayed as a
payment method in your checkout using default settings.

##### Configure PayPal

To configure the settings of your Mollie PayPal payment method, follow
the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to PayPal and click Configure.

Click Edit and configure your settings.

<table>
<caption>Apple Pay settings</caption>
<thead>
<tr class="header">
<th style="text-align: left;"><p>Setting</p></th>
<th style="text-align: center;"><p>Default value</p></th>
<th style="text-align: left;"><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"><p>Logo</p></td>
<td style="text-align: center;"><p>Default logo imported from Mollie</p></td>
<td style="text-align: left;"><p>Upload the image to be displayed as the payment method logo on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Checkout name</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the payment method name to be displayed on your checkout page.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Checkout description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify additional information to be displayed for the payment method on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>API method</p></td>
<td style="text-align: center;"><p>Payments API</p></td>
<td style="text-align: left;"><p>Specify the Mollie API to be used for handling transactions in your web shop:</p>
<ul>
<li><p><a href="https://docs.mollie.com/reference/v2/payments-api/overview" id="UUID-a7852699-80a3-025f-4543-c3a2577347d4_url_dev_payments_api">Payments API</a></p></li>
<li><p><a href="https://docs.mollie.com/reference/v2/orders-api/overview" id="UUID-a7852699-80a3-025f-4543-c3a2577347d4_url_dev_order_api">Orders API</a></p></li>
</ul>
<div class="note">
<p>Klarna payment methods only support the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Allow payment to specific countries</p></td>
<td style="text-align: center;"><p>All countries supported</p></td>
<td style="text-align: left;"><p>Select the countries to be supported by the API method.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Days to expire</p></td>
<td style="text-align: center;"><p>28</p></td>
<td style="text-align: left;"><p>Specify the length of the order expiry period.</p>
<div class="note">
<p>This setting is only available when you use the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Transaction description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the value to be displayed in the payment details description of a transaction listed on the Transactions &gt; Payments page of your Mollie dashboard. The following variables are available:</p>
<ul>
<li><p>{orderNumber}</p></li>
<li><p>{storeName}</p></li>
<li><p>{customerFirstname}</p></li>
<li><p>{customerLastname}</p></li>
<li><p>{customerCompany}</p></li>
<li><p>{cartNumber}.</p></li>
</ul>
<div class="note">
<p>This setting is only available when you use the Payments API.</p>
</div></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Alias for orders overview</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify an alias that will be shown in the Product column the Orders overview page of your Gambio dashboard.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Surcharge</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify an additional charge for a payment transaction in the default currency. If this field is left empty, no surcharge will be added.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Sort order of display in checkout</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify the order in which payment methods are displayed in your checkout.</p>
<ul>
<li><p>The default sort order is the order in which payment methods are displayed in your Mollie dashboard.</p></li>
<li><p>The lowest value is displayed first on your checkout page.</p></li>
</ul></td>
</tr>
</tbody>
</table>

If PayPal isn't already activated, activate it using the Enable payment
method toggle.

Click Update to save your settings.

You now offer Mollie PayPal as a payment method on the checkout page of
your Gambio shop.

#### Enable Przelewy24

##### About Przelewy24

Payments using Przelewy24 are guaranteed and confirmed immediately, so
the payment cannot be reversed by the consumer. In addition, payments
are securely authenticated using Przelewy24 3D-secure. This makes this
payment method particularly suitable for online shops. Read more on the
[Mollie Przelewy24](https://www.mollie.com/en/payments/przelewy24).

##### Install Przelewy24

Make sure you enable Przelewy24 in your Mollie Dashboard under Settings
\> Website profiles \> Payment methods.

To install Przelewy24 in your Gambio shop, follow the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to Przelewy24.

If you see Disabled in the Mollie status column, enable Przelewy24 in
your Mollie Dashboard before you continue.

Click Install.

You have installed Przelewy24 in your Gambio shop. It will be displayed
as a payment method in your checkout using default settings.

##### Configure Przelewy24

To configure the settings of your Mollie Przelewy24 payment method,
follow the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to Przelewy24 and click Configure.

Click Edit and configure your settings.

<table>
<caption>Apple Pay settings</caption>
<thead>
<tr class="header">
<th style="text-align: left;"><p>Setting</p></th>
<th style="text-align: center;"><p>Default value</p></th>
<th style="text-align: left;"><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"><p>Logo</p></td>
<td style="text-align: center;"><p>Default logo imported from Mollie</p></td>
<td style="text-align: left;"><p>Upload the image to be displayed as the payment method logo on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Checkout name</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the payment method name to be displayed on your checkout page.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Checkout description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify additional information to be displayed for the payment method on your checkout page.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>API method</p></td>
<td style="text-align: center;"><p>Payments API</p></td>
<td style="text-align: left;"><p>Specify the Mollie API to be used for handling transactions in your web shop:</p>
<ul>
<li><p><a href="https://docs.mollie.com/reference/v2/payments-api/overview" id="UUID-0b841650-3e18-6610-3236-97ac40a785dc_url_dev_payments_api">Payments API</a></p></li>
<li><p><a href="https://docs.mollie.com/reference/v2/orders-api/overview" id="UUID-0b841650-3e18-6610-3236-97ac40a785dc_url_dev_order_api">Orders API</a></p></li>
</ul>
<div class="note">
<p>Klarna payment methods only support the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Allow payment to specific countries</p></td>
<td style="text-align: center;"><p>All countries supported</p></td>
<td style="text-align: left;"><p>Select the countries to be supported by the API method.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Days to expire</p></td>
<td style="text-align: center;"><p>28</p></td>
<td style="text-align: left;"><p>Specify the length of the order expiry period.</p>
<div class="note">
<p>This setting is only available when you use the Orders API.</p>
</div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Transaction description</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify the value to be displayed in the payment details description of a transaction listed on the Transactions &gt; Payments page of your Mollie dashboard. The following variables are available:</p>
<ul>
<li><p>{orderNumber}</p></li>
<li><p>{storeName}</p></li>
<li><p>{customerFirstname}</p></li>
<li><p>{customerLastname}</p></li>
<li><p>{customerCompany}</p></li>
<li><p>{cartNumber}.</p></li>
</ul>
<div class="note">
<p>This setting is only available when you use the Payments API.</p>
</div></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Alias for orders overview</p></td>
<td style="text-align: center;"><p>—</p></td>
<td style="text-align: left;"><p>Specify an alias that will be shown in the Product column the Orders overview page of your Gambio dashboard.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Surcharge</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify an additional charge for a payment transaction in the default currency. If this field is left empty, no surcharge will be added.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Sort order of display in checkout</p></td>
<td style="text-align: center;"><p>0</p></td>
<td style="text-align: left;"><p>Specify the order in which payment methods are displayed in your checkout.</p>
<ul>
<li><p>The default sort order is the order in which payment methods are displayed in your Mollie dashboard.</p></li>
<li><p>The lowest value is displayed first on your checkout page.</p></li>
</ul></td>
</tr>
</tbody>
</table>

If Przelewy24 isn't already activated, activate it using the Enable
payment method toggle.

Click Update to save your settings.

You now offer Mollie Przelewy24 as a payment method on the checkout page
of your Gambio shop.

### Customise Mollie status mappings

<div class="note">

Changing the standard Mollie-Gambio status mappings may lead to
notification failure. Failed notifications are logged under Modules\>
Modules-Center \> Mollie \> Notifications.

</div>

Mollie uses its own statuses to notify your Gambio shop of order or
payment updates. To ensure your Gambio shop successfully processes the
updates, the Mollie plugin automatically maps the statuses upon
installation. When Mollie sends order and payment updates to your Gambio
shop, it uses its own standard Mollie statuses in its update
notifications. When you install Mollie, the necessary mappings are
automatically created in your Gambio shop so that it can successfully
process the updates.

| Gambio status     | Mollie status       |
| ----------------- | ------------------- |
| Status Created    | Created (Mollie)    |
| Status Authorized | Authorized (Mollie) |
| Status Paid       | Paid (Mollie)       |
| Status Refunded   | Refunded (Mollie)   |

Default status mappings

This is where I'd add the disclaimer that's currently in the prereq
section, preceded by "You can change the status mapping as needed."

To change the Mollie-Gambio status mappings, follow the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to the Order statuses section, and change the status name in
the drop-down menu next to the Gambio status you want.

You have changed the Mollie-Gambio status mapping.

## Test Mollie

### Test Mollie end to end

When your Mollie plugin is in test mode, you can make payments in your
Gambio shop without any real money being transferred. Mollie simulates
test payments and, during the payment simulation, provides you with an
extra page that you can use to see what happens when a payment
transaction succeeds, fails, expires, etc.

To verify that Mollie payment methods are working correctly, follow the
steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Switch on the Test mode toggle.

Make a test purchase in your Gambio shop.

After clicking to pay, you will see the following page, which won't be
displayed during real transactions.

![](image/16218b770dde17.png)

Select the payment status that you wantand click Continue.

If everything went well, you will see a page informing you that the test
order was successful.

### Get Mollie notifications in test

Whenever there is an order or payment update, Mollie sends a "webhook
call" to notify your Gambio shop. To receive these updates, you normally
don't have to do anything extra; Mollie sets everything up for you.

However, if you are in a testing or staging environment, you will need
to ask your server administrator to do the following:

  - Make the following URL publicly available:
    `http(s)://{{your-domain}}/shop.php?do=MollieWebhook`

  - Create a white list for the [Mollie IP
    range](https://help.mollie.com/hc/en-us/articles/213470829).

## Go live with Mollie

When your Mollie plugin is in test mode, payments in your Gambio shop
will not result in real money being transferred. To make sure that
payments occur for real, you need to switch off test mode.

To go live with Mollie, follow the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Switch off the Test mode toggle.

When customers pay on checkout, real sums of money will be transferred
and you will incur Mollie costs for payment. See the [Mollie
pricing](https://www.mollie.com/en/pricing/) for more information.

## Manage orders with Mollie

### Issue refunds

#### About refunds

Provided customers pay for a product using a Mollie payment method, you
can issue refunds straight from your Gambio dashboard. Check out
[Refunds](https://help.mollie.com/hc/en-us/sections/360004838220-Refunds)
in the general Mollie knowledge base for in-depth information on how
Mollie refunds work.

Depending on which API you specified in the settings of a payment
method, you will be able to refund payment for each item in an order
(Orders API) or for the order as a whole (Payments API).

#### Refund with Orders API

If you specified the Orders API in the settings of a payment method, you
will be able to issue a refund for the order as a whole, or for
individual items in the order.

To issue a refund for payments made with the Orders API, follow the
steps below.

Log in to your Gambio dashboard and go to Orders \> Orders.

Click the order number to view the order details.

Scroll down to Mollie Payment Information and click Refunds.

For each item listed, type in the quantity to refund.

Click Refund.

You have issued a full or partial refund for an order.

#### Refund with Payments API

If you specified the Payments API in the settings of a payment method,
you will be able to issue a refund for the order as a whole.

To issue a refund for payments made with the Paymernts API, follow the
steps below.

Log in to your Gambio dashboard and go to Orders \> Orders.

Click the order number to view the order details.

Scroll down to Mollie Payment Information and click Refunds.

(Optional) Change the amount to be refunded.

By default, the Refund amount field will contain the full amount paid.

(Optional) Type in the reason for the refund.

Click Refund.

You have issued a partial or full refund for an order.

### Send payment request

If an order has been created but the customer concerned did not pay, you
can generate a payment link from your Gambio dashboard's order details
page and send it to your customer. The link will direct them to the
checkout page of the order concerned, where they can pay.

Log in to your Gambio dashboard and go to Orders \> Orders.

Click the order number to view the order details.

Scroll down to Mollie Payment Information and click Payment link.

A popup appears with a payment link that you can copy and send to your
customer.

You have generated a payment link that you can use to request your
customer to pay for an order.

### Manage shipments

If you want to receive shipping updates from Mollie, make sure you
specify the [Orders
API](https://docs.mollie.com/reference/v2/orders-api/overview) in your
payment method settings.

When you use the [Orders
API](https://docs.mollie.com/reference/v2/orders-api/overview), Mollie
adds information on shipments to its regular payment information. The
information provided shows you which items in an order have been
shipped, and which still have to be shipped. You can also send partial
shipments that haven't been sent yet.

Log in to your Gambio dashboard and go to Orders \> Orders.

Click the order number to view the order details.

Scroll down to the Mollie Payment Information section and click the
Shipments button.

If there are any partial shipments that you want to send, type in the
Carrier, Tracking code andTracking URL, and click Submit shipment.

You see a list of the shipped and unshipped items, and, if relevant, you
have initiated partial shipments.

### View Mollie notifications

To view Mollie notifications, follow the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to the Notifications section of the page.

You see a list of the notifications that your Gambio shop has received
from Mollie.

## Troubleshoot Mollie

### General troubleshooting procedure

Problems running Mollie Payments for Gambio often result from incorrect
configurationof the various parameters that control its behaviour. The
following steps address most of the issues that we see occurring in
practice and are a good place to start troubleshooting.

**Verify that your API keys are working**

For your maximum security, API calls from your Gambio shop to Mollie are
authenticated and authorised through API keys. Mollie uses two keys for
this purpose, a live API key and a test API key.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Click Verify token.

If you see "A connection was successfully established" for each key,
your API keys are working properly.

**Make sure payment methods are enabled in your Mollie account**

Although you may have activated Mollie payment methods in your Gambio
shop, they won't work unless they are enabled in your Mollie account as
well.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to the Payment methods section and check the value in the
Mollie status column of the payment method list.

If you see Disabled, log in to your Mollie Dashboard, and go to Settings
\> Website profiles \> Payment methods.

Switch on the toggles next to the payment methods you want to enable in
your Gambio shop.

**Make sure payment methods are activated in your Gambio shop**

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to the Payment methods section and check the value in the
Gambio status column of the payment method list.

If you see Inactive here, click Configure next to the payment method and
thenEdit.

Scroll down to the Enable payment method toggle, switch it on, and click
Update.

**Verify that payment amounts are within bank limits**

To cover costs or reduce risk, banks impose minimum and maximum limits
onthe amounts that can be paid with certain payment methods. Read
our[Payment method
limits](https://help.mollie.com/hc/en-us/articles/115000667365-What-is-the-minimum-and-maximum-amount-per-payment-method-)support
article to see which limits Mollie applies.

**Examine Mollie payment notifications**

If a payment transaction fails, Mollie sends the reason for failure to
your Gambio shop.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to the Notifications section and examine the information you
see in the Details column of the order concerned.

**ExamineGambio log files**

Gambio log files record every action and event that take place in your
Gambio shop. The logs provide information on what might have gone wrong,
and are sometimes requested by our [Customer Success
team](https://www.mollie.com/uk/contact/merchants) for analysis. There
are three different logs available: "admin", "php-error-handler", and
"mollie".

The "mollie" log provides event details specific to Mollie Payments for
Gambio. To access the log, open your FTP client and go to the log files
in your Gambio installation folder:
`<path_to_gambio_installation>/logfiles`.

The "admin" and "php-error-handler" logs contain general events and
errors in your Gambio shop. To consult these logs, go toyour Gambio
dashboard \> Toolkit\> Show logs.

The above steps should have helped you to locate the source of the
problems you are experiencing. If not, consult our more specialised
troubleshooting articles, or contact our [Customer Success
team](https://www.mollie.com/uk/contact/merchants).

### Order or payment status not updated in shop

When the status of an order or payment changes, Mollie sends
notification to your website using a "webhook call". If the status of
the order or payment in your shop is not updated, either your website
was unable to process the notification, or the webhook call failed.

To find out why a status update failed, try the following steps:

Verify that you have entered the correct API keys in your shop.

Your shop's Mollie API keys are located in your Gambio dashboard on the
Mollie settings page (Modules\> Modules-Center \> Mollie). Make sure
they are the same as the API keys located in your Mollie dashboard under
Developers \> API keys.

Verify that your website is *not* running in maintenance mode.

Mollie cannot access your website when it is running in maintenance
mode. To make sure your shopis not in maintenance mode, follow the steps
below.

Log in to your Gambio dashboard and go to Content \> Shop
Online/Offline.

Switch on the Actual shopstatus toggle.

Click Save.

Verify that the webhook call concerned succeeded.

Log in to your Mollie dashboard.

Click Orders in the left navigation bar to go to the Orders page.

Click the order concerned.

Check the status of the webhook call.

If the call was unsuccessful, contact our [Customer Success
team](https://www.mollie.com/uk/contact/merchants).

Verify that your shop could process the notification.

If your shop successfully received a notification from Mollie but could
not process it, it will display the reason in your Gambio dashboard in
the Notifications section at the bottom of the Mollie settings page
(Modules\> Modules-Center \> Mollie).

If the above doesn't help you solve the problem, and none of the more
specific troubleshooting procedures apply, contact our [Customer Success
team](https://www.mollie.com/uk/contact/merchants).

### Payment methods not visible

If Mollie payment methods are not visible in your Gambio dashboard, you
have most probably not enabled the payment methods concerned in your
Mollie dashboard.

Make sure the payment methods that you want to offer in your checkout
are enabled in the Mollie Dashboard as described in [Enable Mollie
payment methods](Enable_Mollie_payment_methods.ditamap).

Trigger a refresh of the Mollie payment methods list.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Copy either the live API key or test API key from your Mollie account
and paste it into its respective field.

You'll find the API keys in your Mollie dashboard under Developers \>
API keys.

Change the setting of the [Test
mode](/document/preview/576#UUID-913709e1-1afc-26af-38de-0c60c0f5fcb2)toggle:
if it's on, toggle it off; if it's off, toggle it on.Gambio UI names

Click Save changes and then Cancel to return to the Modules-center.

Select Mollie from the list, and click Uninstall.

Click Install.

The missing payment methods are now visible in the Mollie payment
methods list.

### Mollie log file issues

  - You need a REST client such as Postman to send a request to the
    Mollie API.

  - You need to know your live API key to authorise your method request.
    You will find your API keys in your Mollie dashboard under
    Developers \> API keys.

By default, the Mollie plugin logs as much payment transaction
information as possible to help you solve any problems that may arise.
The more payment transactions your Gambio shop processes, the bigger
your Mollie log file grows and you may run up against the limits of your
hosting web space. To reduce the size of the file, follow the steps
below to eliminate debugging information so that only warnings and
errors are logged.

Log in to your Gambio dashboard and go to Toolkit\> Show logs.

You see a URL with the following form in your browser address bar:
`https://[domain name]/admin/admin.php?do=Logging`

In the URL, replace `Logging` with `MollieSupport` and press Enter.

You see the contents of the Mollie log file:

![](image/16218b770e1346.png)

Note the value of the `isDebugModeEnabled` key. If this is `true`, you
need to change it to `false` by continuing with the steps below. If it
is already `false`, then you will not be able to reduce the size of the
log file any further; you can stop following this procedure.

Open your REST client and create a POST request to the API method that
changes the value of the `isDebugModeEnabled` key to `false`.

| Parameter          | Value                                                    |
| ------------------ | -------------------------------------------------------- |
| Authorisation type | Bearer token                                             |
| Token              | \[your Mollie API key\]                                  |
| Request URL        | `https://[domain name]/admin/admin.php?do=MollieSupport` |
| Request body       | `{"isDebugModeEnabled"="false"}`                         |

POST parameters

Send the request.

If you follow steps 1 and 2 above, you see that the value of the
`isDebugModeEnabled` key is now `false`.

![](image/16218b770e47a5.png)

### Uninstall Mollie

To completely uninstall Mollie from your Gambio shop, you will need an
FTP client such as Filezilla, Free FTP, Cyberduck, or WinSCP.

Completely uninstalling Mollie is not merely a question of clicking the
Uninstall button, you also need to remove it from the module list in
your Gambio dashboard.

To uninstall Mollie from your Gambio shop, follow the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the the module list and click Uninstall.

This uninstalls Mollie, but you still need to remove it from the the
module list.

Using an FTP client, remove the Mollie module folder from the
GXModulesfolder on your web server.

Mollie is uninstalled from your Gambio shop, and you no longer see it
listed as a module in yourGambio dashboard.
