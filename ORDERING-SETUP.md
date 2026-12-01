# BTW dine-in ordering demo

This is a browser-only prototype for restaurant table ordering. It does not accept delivery or pickup orders.

## Table QR setup

1. Publish the site on a public HTTPS address.
2. Open `qr-code.html`, enter the public menu URL, and enter a table number.
3. Generate and print one QR code for each restaurant table.
4. Customers scan the table QR, select dishes, enter their name and mobile number, and place a dine-in order.
5. After submitting, the customer page shows the order status. Staff can update it from the Restaurant manager dashboard or Kitchen screen.

The manager demo login is `manager@example.com` / `ChangeThisPassword`. The credentials are public in the page source and are not secure.

## Demo limitations

Orders and statuses are stored in the browser's local storage. They are not shared between a customer's phone and the restaurant computer, so staff status changes will not reach a customer's phone. The login is also local-only.

Supabase real-time order storage, kitchen notifications across devices, location validation, n8n/Google Sheets automation, and WhatsApp notifications are not configured. Do not rely on this demo for actual restaurant operations. These integrations require a secured backend and the restaurant's service configuration.
