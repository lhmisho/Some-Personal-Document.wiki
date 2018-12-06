Let's say i have a model name InspectionOrder and i need to get it's user when i want to add address of this order user.
the model is ...

```python

class InspectionOrder(models.Model):

    PENDING = 0
    CONFIRMED = 1
    CANCELLED = 2
    PLACED = 3
    ACCEPTED = 4
    REJECTED = 5
    COMPLETED = 6

    STATUS_CHOICES = (
        (PENDING, 'PENDING'),
        (CONFIRMED, 'CONFIRMED'),
        (CANCELLED, 'CANCELLED'),
        (PLACED, 'PLACED'),
        (ACCEPTED, 'ACCEPTED'),
        (REJECTED, 'REJECTED'),
        (COMPLETED, 'COMPLETED'),
    )

    TIME_CHOICES = [(i, i) for i in ['Any Time', '9 AM-12 PM',
                                     '12 PM-3 PM', '3 PM-6 PM', '6 PM-9 PM']]

    number = models.CharField(
        "Job number", max_length=128, db_index=True, default=None, null=True, blank=True)
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    pro = models.ForeignKey(
        ProAccount, on_delete=models.CASCADE, blank=True, null=True, default=None)
    company = models.ForeignKey(
        Company, on_delete=models.CASCADE, blank=True, null=True, default=None)
    subcategory = models.ForeignKey(SubCategory, on_delete=models.CASCADE)
    preferred_date = models.DateField(default=timezone.now)
    preferred_time = models.CharField(max_length=20, choices=TIME_CHOICES)
    status = models.IntegerField(choices=STATUS_CHOICES, default=PENDING)
    basket = models.OneToOneField(
        Basket, on_delete=models.CASCADE, null=True, default=None, blank=True)

    address = models.ForeignKey(UserAddress, on_delete=models.CASCADE, null=True, blank=True, default=None)
    assigned = models.ForeignKey(CompanyResource, on_delete=models.CASCADE, null=True, blank=True, default=None)

    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

```
also i have a userAddress form. by this i will take every orderer's address

```python
class UserAddressForm(PhoneNumberMixin, AbstractAddressForm):

    class Meta:
        model = UserAddress
        fields = [
            'first_name', 'last_name',
            'line1', 'line2', 'line4',
            'phone_number', 'notes',
        ]

    def __init__(self, user, *args, **kwargs):
        initials = {
            'phone_number': str(user.mobile_number),
            'first_name': user.first_name,
            'last_name': user.last_name,
        }
        if kwargs.get('initial') is None or len(kwargs.get('initial')) < 1:
            kwargs = dict(kwargs, initial=initials)
        super(UserAddressForm, self).__init__(*args, **kwargs)
        self.instance.user = user


```
# getting the user in view's 
view.py
-------
```python
class AddCustomAddressView(generic.CreateView):
    form_class = UserAddressChoiceForm
    template_name = 'address/add.html'
    success_url = reverse_lazy('firstcall:admin_inspection_orders')

    def get_form(self, form_class=None):
        """Return an instance of the form to be used in this view."""
        if form_class is None:
            form_class = self.get_form_class()
        """putting user to the form self.inspection_rder.user"""
        return form_class(self.inspection_order.user, **self.get_form_kwargs())

    def form_valid(self, form):
        self.object = form.save(commit=True)
        """now saving the user address"""
        self.inspection_order.address = self.object
        self.inspection_order.save()
        return super(AddCustomAddressView, self).form_valid(form)


    def dispatch(self, request, pk, *args, **kwargs):
        """graving the id of inspection order """
        self.inspection_order = InspectionOrder.objects.get(pk=pk)
        return super().dispatch(request, *args, **kwargs)

```