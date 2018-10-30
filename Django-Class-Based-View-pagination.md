Manage view 
-----------
**myproj/views.py**
suppose we want to paginate by 20 colomn per page
```python
class myClsss(ListView):
    paginate_by = 20
```

Now it's time to manage our template
------------------------------------
**my_list.html**
```html
<body>
{% if object_list %}
     <table>
     ............................
     ..............................
     </table>
     {# .... **Now the pagination section** .... #}
        {% if is_paginated %}
            <ul class="pagination">
                <!-- <span class="page-links"> -->
                    {% if page_obj.has_previous %}
                    <li> 
                        <!-- here /dashboard/data/ is my url -->
                        <span><a  href="/dashboard/data/?page={{ page_obj.previous_page_number }}"><<</a></span>
                    </li>
                    {% endif %}
                    <!-- <span class="page-current"> -->
                     <li>
                        <span>Page {{ page_obj.number }} of {{ page_obj.paginator.num_pages }}.</span>
                    </li>
                    {% if page_obj.has_next %}
                    <!-- <span class="page-current"> -->
                    <li>
                         <!-- here /dashboard/data/ is my url -->
                        <span><a  href="/dashboard/data/?page={{ page_obj.next_page_number }}">>></a></span>
                    </li>
                    {% endif %}
                <!-- </span> -->
            </ul>
        {% endif %}
{%endif%}
<body/>
```