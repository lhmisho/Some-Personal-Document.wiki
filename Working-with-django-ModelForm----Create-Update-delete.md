Creating form..
---------------
**forms.py**

```python

class _MobileNumberHelperForm(forms.Form):
    mobile_number = PhoneNumberField()

class MobileDataForm(forms.ModelForm):

    division = forms.ModelChoiceField(queryset=Location.get_division_queryset())

    city = forms.ModelChoiceField(queryset=Location.get_city_queryset())

    thana = forms.ModelChoiceField(queryset=Location.get_thana_queryset())

    class Meta:
        model = MobileNumberData
        fields = ['store_name']

    def clean(self):
        cleaned_data = super().clean()
        mobile_numbers = self.data.getlist('mobile_numbers[]')

        if not mobile_numbers:
            raise forms.ValidationError('Mobile Numbers are required')
        else:
            for mobile_number in mobile_numbers:
                tf = _MobileNumberHelperForm(data={'mobile_number': mobile_number})
                if not tf.is_valid():
                    raise forms.ValidationError('%s is not a valid mobile number' % mobile_number)
        self.mobile_numbers = mobile_numbers
        return cleaned_data

    def save(self, commit=False):
        instance = super().save(commit=False)
        # Location
        instance.location = self.cleaned_data['thana']
        # Mobile Numbers
        instance.numbers = self.mobile_numbers
        instance.save()
        return instance
```

Managing Views
--------------
**views.py**

```python

@method_decorator(login_required, name='dispatch')
class MobileDataTableView(tables.SingleTableView):
    table_class = j_tables.MobileNumberDataTable
    template_name = "dashboard/mobile_number_data/table.html"
    queryset = models.MobileNumberData.objects.filter(deleted_at=None)

@method_decorator(login_required, name='dispatch')
class MobileDataCreateView(editViews.FormView):
    form_class = forms.MobileDataForm
    template_name = "dashboard/mobile_number_data/form.html"
    success_url = reverse_lazy('mobile_data.index')

    def form_valid(self, form):
        form.save()
        return super().form_valid(form)


@method_decorator(login_required, name='dispatch')
class MobileDataUpdateView(UpdateView):
    form_class = forms.MobileDataForm
    template_name = "dashboard/mobile_number_data/update.html"


    def get_object(self, queryset=None):
        id = self.kwargs['id']
        return models.MobileNumberData.objects.get(_id=id)

    def form_valid(self, form):
        form.save()
        return HttpResponseRedirect(reverse('mobile_data.index'))

####################################################

@login_required
def mobile_data_delete_view(request, id):
    try:
        models.MobileNumberData.objects.filter(pk=id).delete()
        return redirect(reverse('mobile_data.index'))
    except Exception as e:
        return response.HttpResponseNotFound()


@method_decorator(login_required, name='dispatch')
class MobileDataView(TemplateView):
    template_name = 'dashboard/mobile_number_data/show.html'

    def dispatch(self, request, id, *args, **kwargs):
        self.id = id
        return super().dispatch(request, *args, **kwargs)

    def get_context_data(self):
        context = super().get_context_data()
        context['obj'] = models.MobileNumberData.objects.get(_id=self.id)
        return context
```

Playing with model
------------------
**models.py**
```python
class MobileNumberData(models.Model):
    _id = models.ObjectIdField()
    location = models.ForeignKey(Location, on_delete=models.PROTECT, blank=True)
    store_name = models.CharField(max_length=255)
    numbers = models.ListField(blank=True)

    REJECTED = 0; PENDING = 1; REVIEWED = 2; APPROVED = 3
    status = models.IntegerField(choices=[
        (PENDING, 'PENDING'),
        (REVIEWED, 'REVIEWED'),
        (APPROVED, 'APPROVED'),
        (REJECTED, 'REJECTED')
    ], default=1)

    added_by = models.ForeignKey(User, on_delete=models.PROTECT)
    reviewed_by = models.ForeignKey(User, on_delete=models.PROTECT, related_name='m_reviewed_by', default=None)
    approved_by = models.ForeignKey(User, on_delete=models.PROTECT, related_name='m_approved_by', default=None)
    rejected_by = models.ForeignKey(User, on_delete=models.PROTECT, related_name='m_rejected_by', default=None)

    created_at = models.DateTimeField(auto_now_add=True)
    modified_at = models.DateTimeField(auto_now=True)
    deleted_at = models.DateField(default=None)

    objects = SoftDeleteManager()
```
Managing Template
-----------------
**update.html**
```html
{% extends 'layouts/two_column.html' %}

{% load humanize widget_tweaks custom_tags %}

{% block 'content-header' %}
<h4><i class="fa fa-th"></i> Update Mobile Information</h4>
{% endblock %}

{% block 'content' %}
<div class="row">
    <div class="col-xs-12 col-md-4 col-md-offset-4">
        <div class="box">
        <div class="box-header">
            <h3 class="box-title">Update</h3>

            <div class="box-tools">
                <a href="{% url 'mobile_data.index' %}" class="btn btn-primary btn-sm pull-right">
                    <i class="fa fa-grid"></i> List
                </a>
            </div>
        </div>
        <!-- /.box-header -->
        <div class="box-body">
                {% include 'partials/form_errors.html' %}
            <div class="row">
                <div class="col-md-12">
                    <form method="post">
                        {% csrf_token %}

                        <div class="row">
                            <div class="col-sm-12 form-group">
                                <div class="form-group">
                                    <label>{{ form.store_name.label }}</label>
                                    {% render_field form.store_name id="store_name" class="form-control" %}
                                </div>
                            </div>
                            <div class="col-sm-12 form-group">
                                <div class="form-group">
                                    <label>{{ form.division.label }}</label>
                                    {% render_field form.division id="division" class="form-control" %}
                                </div>
                            </div>
                            <div class="col-sm-12 form-group">
                                <label>{{ form.city.label }}</label>
                                {% render_field form.city id="city" class="form-control" %}
                            </div>

                            <div class="col-sm-12 form-group">
                                <label>{{ form.thana.label }}</label>
                                {% render_field form.thana id="thana" class="form-control" %}
                            </div>

                            <div class="col-sm-12 form-group">
                                <label>Mobile Number</label>
                                <div class="row">
                                    <div class="col-sm-9">
                                        <input type="text" class="form-control" value="{{form.numbers}}" name="mobile_number_input" />
                                        <span class="text-danger" style="display:none" id="mn_error_text">Invalid Mobile Number</span>
                                    </div>
                                    <div class="col-sm-3">
                                        <button class="btn btn-info btn-sm" id="addNumber" type="button"><i class="fa fa-plus"></i></button>
                                    </div>
                                </div>
                                <ul class="list-group" id="selectedNumbers" style="margin-top:10px">
                                </ul>
                            </div>
                        </div>
                        <div class="form-group">
                            <button type="submit" class="btn btn-success">Create</button>
                        </div>
                    </form>
                </div>
            </div>
        </div>
        <!-- /.box-body -->
        </div>
        <!-- /.box -->
    </div>
    </div>



{% endblock %}



{% block 'js' %}
<script type="text/javascript">
    var NUMBERS = []
    var VERIFY_URL = '/api/v1/validate_phone_number'
    function build_item(number) {
        return `
            <li class="list-group-item">
                ${number}
                <input type="hidden" name="mobile_numbers[]" value="${number}" />
                <button type="button" class="btn-xs btn-danger pull-right" onclick="remove_number('${number}')">
                    <i class="fa fa-times"></i>
                </button>
            </li>
        `
    }

    function remove_number(number) {
        var index = NUMBERS.indexOf(number);
        if (index > -1) {
            NUMBERS.splice(index, 1);
            build()
        }
    }

    function build() {
        var html_to_add = ''
        for(var i=0; i<NUMBERS.length; i++){
            html_to_add += build_item(NUMBERS[i])
        }
        $('#selectedNumbers').html(html_to_add)
    }

    function add_number_from_input() {
        var val = $('input[name=mobile_number_input]').val()
        val = val.trim()
        if (val != '' && NUMBERS.indexOf(val) == -1) {
            fetch(VERIFY_URL + '?phone_number='+val, {
                credentials: 'same-origin'
            }).then(function(response) {
                return response.json()
            }).then(function (response) {
                if (response.valid) {
                    NUMBERS.push(val)
                    $('input[name=mobile_number_input]').val('')
                    $('#mn_error_text').hide()
                    build()
                } else {
                    $('#mn_error_text').fadeIn()
                }
            })
        }
    }
    $(document).ready(function() {


        $('input[name=mobile_number_input]').keypress(function(event) {
            if(event.keyCode == 13){
                event.preventDefault()
                add_number_from_input()
            }
        })

        $('#addNumber').on('click', function() {
            add_number_from_input()
        })

        {% comment %} {% if form.instance %}
            {% for contact_number in form.instance.mobile_numbers %}
                NUMBERS.push('{{ contact_number.mobile_number }}')
            {% endfor %}
            build()
        {% endif %} {% endcomment %}

        {% if request.POST %}
            {% call_method request.POST 'getlist' 'mobile_numbers[]' as lst %}
            NUMBERS = {{ lst|safe }}
            build()
        {% endif %}
    })
</script>

<script type="text/javascript">

    var LOCATION_URL = '/api/v1/locations/'
    function get_location_data(parent, location_type, callback) {
        fetch(LOCATION_URL + '?parent='+parent+'&location_type='+location_type, {credentials: "same-origin"})
        .then(function(response) {
            return response.json()
        }).then(function(data) {
            callback(data)
        })
    }

    function result_to_options(result) {
        var options = ''
        for(var i = 0; i<result.results.length; i++) {
            options += `<option value='${result.results[i]._id}'>${result.results[i].name}</option>`
        }
        return options
    }

    function change_city(e) {
        var selected_division = $('#division :selected').val()
        get_location_data(selected_division, 2, function (data) {
            var options = result_to_options(data)
            $('#city').html(options)
            change_thana()
        })

    }

    function change_thana(e) {
        var selected_city = $('#city').val()
        get_location_data(selected_city, 4, function (data) {
            var options = result_to_options(data)
            $('#thana').html(options)
        })
    }

    $(document).ready(function () {

        // change city on division change
        $('#division').change(change_city)

        // change thana on city change
        $('#city').change(change_thana)
    })

</script>
<!-- <script src="https://maps.googleapis.com/maps/api/js?key=AIzaSyARLJBKcxL-NfKpwRiIP_SV3ngr9dHm0Fo&callback=initMap"
async defer></script> -->
{% endblock %}

```
**create.html**
```html
{% extends 'layouts/two_column.html' %}

{% load humanize widget_tweaks custom_tags %}

{% block 'content-header' %}
<h4><i class="fa fa-th"></i> Update Mobile Information</h4>
{% endblock %}

{% block 'content' %}
<div class="row">
    <div class="col-xs-12 col-md-4 col-md-offset-4">
        <div class="box">
        <div class="box-header">
            <h3 class="box-title">Update</h3>

            <div class="box-tools">
                <a href="{% url 'mobile_data.index' %}" class="btn btn-primary btn-sm pull-right">
                    <i class="fa fa-grid"></i> List
                </a>
            </div>
        </div>
        <!-- /.box-header -->
        <div class="box-body">
                {% include 'partials/form_errors.html' %}
            <div class="row">
                <div class="col-md-12">
                    <form method="post">
                        {% csrf_token %}

                        <div class="row">
                            <div class="col-sm-12 form-group">
                                <div class="form-group">
                                    <label>{{ form.store_name.label }}</label>
                                    {% render_field form.store_name id="store_name" class="form-control" %}
                                </div>
                            </div>
                            <div class="col-sm-12 form-group">
                                <div class="form-group">
                                    <label>{{ form.division.label }}</label>
                                    {% render_field form.division id="division" class="form-control" %}
                                </div>
                            </div>
                            <div class="col-sm-12 form-group">
                                <label>{{ form.city.label }}</label>
                                {% render_field form.city id="city" class="form-control" %}
                            </div>

                            <div class="col-sm-12 form-group">
                                <label>{{ form.thana.label }}</label>
                                {% render_field form.thana id="thana" class="form-control" %}
                            </div>

                            <div class="col-sm-12 form-group">
                                <label>Mobile Number</label>
                                <div class="row">
                                    <div class="col-sm-9">
                                        <input type="text" class="form-control" value="{{form.numbers}}" name="mobile_number_input" />
                                        <span class="text-danger" style="display:none" id="mn_error_text">Invalid Mobile Number</span>
                                    </div>
                                    <div class="col-sm-3">
                                        <button class="btn btn-info btn-sm" id="addNumber" type="button"><i class="fa fa-plus"></i></button>
                                    </div>
                                </div>
                                <ul class="list-group" id="selectedNumbers" style="margin-top:10px">
                                </ul>
                            </div>
                        </div>
                        <div class="form-group">
                            <button type="submit" class="btn btn-success">Create</button>
                        </div>
                    </form>
                </div>
            </div>
        </div>
        <!-- /.box-body -->
        </div>
        <!-- /.box -->
    </div>
    </div>



{% endblock %}



{% block 'js' %}
<script type="text/javascript">
    var NUMBERS = []
    var VERIFY_URL = '/api/v1/validate_phone_number'
    function build_item(number) {
        return `
            <li class="list-group-item">
                ${number}
                <input type="hidden" name="mobile_numbers[]" value="${number}" />
                <button type="button" class="btn-xs btn-danger pull-right" onclick="remove_number('${number}')">
                    <i class="fa fa-times"></i>
                </button>
            </li>
        `
    }

    function remove_number(number) {
        var index = NUMBERS.indexOf(number);
        if (index > -1) {
            NUMBERS.splice(index, 1);
            build()
        }
    }

    function build() {
        var html_to_add = ''
        for(var i=0; i<NUMBERS.length; i++){
            html_to_add += build_item(NUMBERS[i])
        }
        $('#selectedNumbers').html(html_to_add)
    }

    function add_number_from_input() {
        var val = $('input[name=mobile_number_input]').val()
        val = val.trim()
        if (val != '' && NUMBERS.indexOf(val) == -1) {
            fetch(VERIFY_URL + '?phone_number='+val, {
                credentials: 'same-origin'
            }).then(function(response) {
                return response.json()
            }).then(function (response) {
                if (response.valid) {
                    NUMBERS.push(val)
                    $('input[name=mobile_number_input]').val('')
                    $('#mn_error_text').hide()
                    build()
                } else {
                    $('#mn_error_text').fadeIn()
                }
            })
        }
    }
    $(document).ready(function() {


        $('input[name=mobile_number_input]').keypress(function(event) {
            if(event.keyCode == 13){
                event.preventDefault()
                add_number_from_input()
            }
        })

        $('#addNumber').on('click', function() {
            add_number_from_input()
        })

        {% comment %} {% if form.instance %}
            {% for contact_number in form.instance.mobile_numbers %}
                NUMBERS.push('{{ contact_number.mobile_number }}')
            {% endfor %}
            build()
        {% endif %} {% endcomment %}

        {% if request.POST %}
            {% call_method request.POST 'getlist' 'mobile_numbers[]' as lst %}
            NUMBERS = {{ lst|safe }}
            build()
        {% endif %}
    })
</script>

<script type="text/javascript">

    var LOCATION_URL = '/api/v1/locations/'
    function get_location_data(parent, location_type, callback) {
        fetch(LOCATION_URL + '?parent='+parent+'&location_type='+location_type, {credentials: "same-origin"})
        .then(function(response) {
            return response.json()
        }).then(function(data) {
            callback(data)
        })
    }

    function result_to_options(result) {
        var options = ''
        for(var i = 0; i<result.results.length; i++) {
            options += `<option value='${result.results[i]._id}'>${result.results[i].name}</option>`
        }
        return options
    }

    function change_city(e) {
        var selected_division = $('#division :selected').val()
        get_location_data(selected_division, 2, function (data) {
            var options = result_to_options(data)
            $('#city').html(options)
            change_thana()
        })

    }

    function change_thana(e) {
        var selected_city = $('#city').val()
        get_location_data(selected_city, 4, function (data) {
            var options = result_to_options(data)
            $('#thana').html(options)
        })
    }

    $(document).ready(function () {

        // change city on division change
        $('#division').change(change_city)

        // change thana on city change
        $('#city').change(change_thana)
    })

</script>
<!-- <script src="https://maps.googleapis.com/maps/api/js?key=AIzaSyARLJBKcxL-NfKpwRiIP_SV3ngr9dHm0Fo&callback=initMap"
async defer></script> -->
{% endblock %}

```
**show.html**
```html
{% extends 'layouts/two_column.html' %}

{% load humanize widget_tweaks %}

{% block 'content-header' %}
<h4><i class="fa fa-th"></i> {{ obj.store_name }}</h4>
{% endblock %}

{% block 'content' %}
<div class="row">
    <div class="col-xs-12 col-md-4 col-md-offset-4">
        <div class="box">
        <div class="box-header">
            <h3 class="box-title">{{ obj.store_name }}</h3>
        </div>
        <!-- /.box-header -->
        <div class="box-body">
            <div class="row">
                <div class="col-md-12">
                    <p>Location: {{ obj.location.to_string }}</p>
                    <p>Mobile Numbers:
                        <ul>
                            {% for mobile_number in obj.numbers %}
                                <li>{{ mobile_number }}</li>
                            {% endfor %}
                        </ul>
                    </p>

                </div>
            </div>
        </div>
        <!-- /.box-body -->
        </div>
        <!-- /.box -->
    </div>
    </div>



{% endblock %}
```

**table.html**
```html
{% extends 'layouts/two_column.html' %}
{% load django_tables2 widget_tweaks %}

{% block 'content-header' %}
<h4><i class="fa fa-phone"></i> Mobile Number Data</h4>
{% endblock %}

{% block 'content' %}

{% if filter %}
<div class="row">
    <div class="col-xs-12">
        <div class="box">
            <div class="box-body">
                <form method="GET" class="form-inline">
                    {% for field in filter.form %}
                        <div class="form-group">
                            <label>{{ field.label }}</label>
                            {% render_field field class='form-control' %}
                        </div>
                    {% endfor %}
                    <div class="form-group">
                        <button type="submit" class="btn btn-info btn-sm">Filter</button>
                    </div>
                </form>
            </div>
        </div>
    </div>
</div>
{% endif %}
<div class="row">
    <div class="col-xs-12">

        <div class="box">

            <div class="box-header">
            <h3 class="box-title">Mobile Number Data List</h3>

            <div class="box-tools">
                <a href="{% url 'mobile_data.create' %}" class="btn btn-primary btn-sm pull-right">
                    <i class="fa fa-plus"></i> New
                </a>
            </div>
        </div>
        <!-- /.box-header -->
        <div class="box-body table-responsive no-padding">
            {% render_table table %}
        </div>

    </div>
        <!-- /.box -->
    </div>
    </div>


    <div class="modal fade" id="deleteConfirmModal" tabindex="-1" role="dialog" aria-labelledby="deleteConfirmModal">
        <div class="modal-dialog" role="document">
          <div class="modal-content">
            <div class="modal-header">
              <button type="button" class="close" data-dismiss="modal" aria-label="Close"><span aria-hidden="true">&times;</span></button>
              <h4 class="modal-title" id="deleteConfirmModal">Delete Confirmation</h4>
            </div>
            <div class="modal-body">
              <p>Are you sure you want to delete this data? <br><i>Delete action is not reversable.</i></p>
            </div>
            <div class="modal-footer">
              <button type="button" class="btn btn-default" data-dismiss="modal">Cancel</button>
              <button type="button" class="btn btn-danger" data-dismiss="modal" id="confirmDeleteBtn">Delete</button>
            </div>
          </div>
        </div>
      </div>


{% endblock %}




{% block 'js' %}
<script type="text/javascript">
    $(document).ready(function () {
        $('.deleteButton').on('click', function(e) {
            e.preventDefault()
            var deleteUrl = $(this).data('url')
            console.log(deleteUrl)
            $('#deleteConfirmModal').modal()
            $('#confirmDeleteBtn').on('click', function(e) {
                window.location = deleteUrl
            })
        })
    })
</script>
{% endblock %}
```