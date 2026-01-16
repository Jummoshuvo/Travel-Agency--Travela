# TODO: Add Payment Gateways (bKash, Nagad, Mastercard, Visa)

## Steps to Complete

- [ ] Update packages/models.py: Expand payment_method choices to include 'bKash', 'Nagad', 'Mastercard', 'Visa', and keep 'On Site'.
- [ ] Run Django migrations after model changes.
- [ ] Update templates/travel_package_booking.html: Add new options to the select dropdown and update payment icons to include bKash and Nagad logos.
- [ ] Modify packages/views.py: Update booking_handler_view to handle different online payment methods. For Mastercard/Visa, integrate Stripe (simulate for demo). For bKash/Nagad, simulate payment processing.
- [ ] Create/update templates/payment.html: A page to select or confirm the specific gateway.
- [ ] Update templates/payment_success.html: Ensure it displays the correct payment method.
- [ ] Add URL patterns in packages/urls.py if needed for new views.
- [ ] Add bKash and Nagad logo images to static/img/ (bkash-logo.png, nagad-logo.png).
- [ ] Install Stripe SDK (pip install stripe) if integrating real payments.
- [ ] Add API keys for gateways in settings (for demo, use test keys).
- [ ] Test booking flow for each payment method.
