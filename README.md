# Karvai Gold Order Desk

A small browser app for preparing an order invoice and courier address labels.

## Open it

Open `index.html` in a current desktop browser. Keep the `assets` folder beside it so the invoice logo loads. There is no installation or sign-in.

## Create a shipment

1. Paste the WhatsApp delivery address into **Paste WhatsApp address**. Add the customer's name and phone in their fields if they are not already included.
2. For end-of-day batch printing, paste one customer's address and click **Add to batch** once for each customer/box. Product rows do not create address labels. The list is saved in this browser on this device. **Print batch** confirms the number of labels and A4 sheets, then lays out four A6 customer labels per sheet; remove mistaken entries or clear the batch when done.
3. Update the invoice number/date and product rows. Quantity and rate are editable; line totals and the payable amount update automatically.
4. Use **Invoice PDF**, **Customer label PDF**, or **Sender label PDF** for individual documents. Each opens the browser print dialog; choose **Save as PDF**. The invoice is A4, the customer label is one A6 page, and the sender label has four copies on one A4 sheet. Print labels at 100% / actual size.

The draft is saved in local browser storage on this device. **New order** clears the current draft. The tax rate starts at 0%, and HSN/SAC starts at 23099090, following the supplied invoice sample; both can be edited. The terms and declaration are reproduced from that sample.
