### Tests in the NightLife App

The purpose of testing in the NightLife app is to ensure that all core functionalities work as expected, providing a seamless and reliable experience for users. Automated tests help verify:

- **Model Integrity**: Ensures database models, such as `NightClub`, `Ticket`, and `Order`, behave as expected.
- **View Responses**: Confirms that views return the correct HTTP status codes and render the appropriate templates.
- **Form Validation**: Validates forms to ensure proper handling of user input.
- **Business Logic**: Verifies critical logic, such as order calculations and payment processing, works correctly.

Running tests regularly helps maintain application stability and prevent regressions as new features are added. Use the following command to execute the tests:

```bash
python manage.py test
```

By incorporating these tests, we aim to deliver a robust, high-quality app that meets user expectations.

Tests.py:
```bash
from django.test import TestCase
from django.urls import reverse
from django.contrib.auth.models import User
from tickets.models import NightClub, Ticket, CartItem, Order, Payment

class NightClubModelTest(TestCase):
    def setUp(self):
        self.nightclub = NightClub.objects.create(
            name="The Grand Club",
            address="123 Party Street",
            description="A fun and exciting nightclub."
        )

    def test_nightclub_creation(self):
        """Test if the nightclub is created successfully."""
        self.assertEqual(self.nightclub.name, "The Grand Club")
        self.assertEqual(self.nightclub.address, "123 Party Street")

    def test_nightclub_str_representation(self):
        """Test the string representation of the nightclub."""
        self.assertEqual(str(self.nightclub), "The Grand Club")


class TicketModelTest(TestCase):
    def setUp(self):
        self.nightclub = NightClub.objects.create(name="The VIP Lounge")
        self.ticket = Ticket.objects.create(
            nightclub=self.nightclub,
            ticket_type='vip',
            price=100.00,
            description="Access to the VIP area"
        )

    def test_ticket_creation(self):
        """Test if the ticket is created successfully."""
        self.assertEqual(self.ticket.ticket_type, 'vip')
        self.assertEqual(self.ticket.price, 100.00)

    def test_ticket_str_representation(self):
        """Test the string representation of the ticket."""
        self.assertEqual(str(self.ticket), "vip - The VIP Lounge")


class CartItemModelTest(TestCase):
    def setUp(self):
        self.user = User.objects.create_user(username='testuser', password='password')
        self.nightclub = NightClub.objects.create(name="Dance Hall")
        self.ticket = Ticket.objects.create(nightclub=self.nightclub, ticket_type='normal', price=50.00)
        self.cart_item = CartItem.objects.create(user=self.user, ticket=self.ticket, quantity=2)

    def test_cart_item_creation(self):
        """Test if the cart item is created successfully."""
        self.assertEqual(self.cart_item.quantity, 2)
        self.assertEqual(self.cart_item.ticket, self.ticket)
        self.assertEqual(self.cart_item.user, self.user)

    def test_cart_item_str_representation(self):
        """Test the string representation of the cart item."""
        self.assertEqual(str(self.cart_item), "2 of Normal Cover")


class OrderModelTest(TestCase):
    def setUp(self):
        self.user = User.objects.create_user(username='testuser', password='password')
        self.order = Order.objects.create(user=self.user, total_price=200.00)

    def test_order_creation(self):
        """Test if the order is created successfully."""
        self.assertEqual(self.order.total_price, 200.00)
        self.assertEqual(self.order.user, self.user)

    def test_order_str_representation(self):
        """Test the string representation of the order."""
        self.assertEqual(str(self.order), f"Order - {self.user.username}")


class PaymentModelTest(TestCase):
    def setUp(self):
        self.user = User.objects.create_user(username='testuser', password='password')
        self.order = Order.objects.create(user=self.user, total_price=300.00)
        self.payment = Payment.objects.create(order=self.order, amount=300.00, payment_status='completed')

    def test_payment_creation(self):
        """Test if the payment is created successfully."""
        self.assertEqual(self.payment.amount, 300.00)
        self.assertEqual(self.payment.payment_status, 'completed')
        self.assertEqual(self.payment.order, self.order)

    def test_payment_str_representation(self):
        """Test the string representation of the payment."""
        self.assertEqual(str(self.payment), f"Payment for Order {self.order.id}")


class NightClubListViewTest(TestCase):
    def setUp(self):
        self.nightclub = NightClub.objects.create(name="Party Zone")

    def test_nightclub_list_view_status_code(self):
        """Test if the nightclub list view returns a status code 200."""
        response = self.client.get(reverse('nightclub-list'))  # Replace with your actual URL name
        self.assertEqual(response.status_code, 200)

    def test_nightclub_list_view_template(self):
        """Test if the correct template is used."""
        response = self.client.get(reverse('nightclub-list'))
        self.assertTemplateUsed(response, 'tickets/nightclub_list.html')  # Replace with your actual template


class TicketListViewTest(TestCase):
    def setUp(self):
        self.nightclub = NightClub.objects.create(name="The Grand Club")
        Ticket.objects.create(nightclub=self.nightclub, ticket_type='vip', price=120.00)

    def test_ticket_list_view_status_code(self):
        """Test if the ticket list view returns a status code 200."""
        response = self.client.get(reverse('ticket-list', kwargs={'pk': self.nightclub.id}))  # Adjust URL name
        self.assertEqual(response.status_code, 200)

    def test_ticket_list_view_template(self):
        """Test if the correct template is used."""
        response = self.client.get(reverse('ticket-list', kwargs={'pk': self.nightclub.id}))
        self.assertTemplateUsed(response, 'tickets/ticket_list.html')  # Replace with your actual template

```