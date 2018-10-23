Managing query on models.py for event-manage
--------------------------------------------
**models.py**
```python
class EventListPage(AbstractTranslatablePage):

    def get_context(self, request):
        context = super(EventListPage, self).get_context(request)

        # Get the full unpaginated listing of resource pages as a queryset -
        # replace this with your own query as appropriate

        now = timezone.now()
        upcoming_resources = EventPage.objects.filter(from_date__gte=now).order_by('from_date')
        all_resources = EventPage.objects.filter(from_date__lt=now).order_by('-from_date')

        paginator = Paginator(all_resources, 12) # Show 5 resources per page
        paginator_two =Paginator(upcoming_resources, 12) 
        page = request.GET.get('page')
        try:
            resources = paginator.page(page)
            resources_two = paginator_two.page(page)
        except PageNotAnInteger:
            # If page is not an integer, deliver first page.
            resources = paginator.page(1)
            resources_two = paginator_two.page(1)
        except EmptyPage:
            # If page is out of range (e.g. 9999), deliver last page of results.
            resources = paginator.page(paginator.num_pages)
            resources_two = paginator_two.page(paginator_two.num_pages)

            # make the variable 'resources' available on the template
            context['events'] = resources
            context['upcoming_events'] = resources_two
            return context
```
Managing in templates
---------------------
**event.html**

```python
{% for event in upcoming_events.object_list %}
# if i want passed event than i can use {%for event in events.object_list %} that's it 
    <div class="event-single">
        <div class="row">
            <div class="col-md-3 col-12 date">
                <p class="month">{{ event.from_date|date:'F' }}</p>
                <p class="day">{{ event.from_date|date:'d' }}</p>
                <p class="year">{{ event.from_date|date:'Y' }}</p>
            </div>
            <div class="col-md-9 col-12">
                <div class="event-details-wrap">
                    <a href="{{ event.get_url }}">
                            <p class="eventCity">{{ event.trans_title }}</p>
                        </a>
                        {% if event.trans_short_description %}
                            <div class="short_description" style="margin-top:10px">{{ event.trans_short_description|safe }}</div>
                        {% endif %}
                </div>
            </div>
        </div>
    </div>
{% endfor %}
```