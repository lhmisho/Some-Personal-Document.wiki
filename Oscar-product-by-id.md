ref: ecommers/catalog and ecommerce/template/themes/theme_5/catalogue/category_grid_ajax.html and 
-------------------------------------------------------------------------------------------------
ecommerce/template/themes/theme_5/catalogue/partials/product.html
----------------------------------------------------------------- 
override catalogue model
**catalogue/models.py**

```python
from oscar.apps.catalogue import abstract_models
class Category(abstract_models.AbstractCategory):
    category_icon = models.ImageField(_('Icon'), upload_to='categories', blank=True, null=True, max_length=255, default=None)

    @property
    def products(self):
        return self.product_set.filter()

    @property
    def get_slider_products(self):
        return self.products.order_by('ordering')[0:config.NUMBER_OF_PRODUCT_IN_GROUP]

from oscar.apps.catalogue.models import *  # noqa isort:skip
```

**views.py**
```python
from oscar.core.loading import get_model
Category = get_model('catalogue', 'Category')
class CatalogueView(core_views.CatalogueView):
    def get_context_data(self, **kwargs):
        context = super(CatalogueView, self).get_context_data(**kwargs)
        categories = Category.objects.filter()
        li = list(map(lambda x:x.name, categories))
        print(li)
        context['categories'] = categories
        return context
```

**gridAjax.html**
```html
{% load currency_filters %}
{% load thumbnail %}
{% load product_tags %}
{% load i18n %}

<style type="text/css">
    .owl-carousel .owl-stage {
        display: flex;
        flex-direction: row;
    }
    .learnMoreBtn {
        display: block;
        padding: 3px 20px;
        background: rgba(0, 114, 246, 0.75);
        text-transform: uppercase;
        letter-spacing: 2px;
        color: #fff;
        margin-top: 20px;
        font-size: 14px;
    }
    .owl-carousel .owl-item, .store_product, .viewMoreCard {
        min-height: 100%;
        float: none;
    }
    .product_category_title a {
        font-size: 18px;
        text-transform: uppercase;
        letter-spacing: 2px;
    }
    .detailBtn {
        padding: .5rem 1.5rem;
        align-items: center;
        color: #444;
        background: #FEFEFE;
        border-bottom: 1px solid #f5f5f5;
        text-transform: uppercase;
        letter-spacing: 1.5px;
    }
    .detailBtn:last-child {
        border-bottom: none;
    }
    .detailBtn:hover {
        background: #00b3ee;
        color: #fff;
    }
    .detailBtn:hover i.fa {
        color: #fff;
    }
    .detailBtn i.fa {
        color: #888;
    }

    .content-wrapper {
        margin-top: 0 !important;
        padding-top: 20px;
        background: rgb(242,243,245);
    }

    .product:hover {
        z-index: inherit !important;
    }
    .owl-nav {
        position: absolute;
        top: -45px;
        right: 0;
    }
    .owl-nav button {
        margin-left: 10px !important;
    }
    .owl-nav i.fa {
        color: #888;
    }
    .btnProductMainAction {
        font-size: 12px;
        text-transform: uppercase;
        letter-spacing: 1px;
        font-weight: bold;
    }
</style>
<div class="container">
    <div class="row">
        <div class="col-md-12 mb-30">
            {% if categories %}
                {% for cat in categories %}

                    <div class="row {% if forloop.counter != 1 %}mt-60{% endif %}">
                        <div class="col-12">
                            <h4 class="product_category_title" style="margin-bottom: 20px">
                                <a href="{{ cat.get_absolute_url }}" style="color:#888">{{ cat.name }}</a>
                            </h4>
                        </div>
                        <div class="col-12">
                            <div class="owl-carousel product_slide">
                                {% for product in cat.get_slider_products %}
                                     {% render_product product %}
                                {% endfor %}

                                <div class="card viewMoreCard border-0" style="height: 100%;">
                                    <div class="card-body d-flex flex-column justify-content-center">
                                        <p style="font-size: 21px; line-height: 25px; margin-bottom: 20px">Try, Buy, or learn more about {{ cat.name }}.</p>
                                        <a class="learnMoreBtn" href="{{ cat.get_absolute_url }}">See All Products</a>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                {% endfor %}
            {% elif products %}
                <div class="row">
                    {% for product in products %}
                        <div class="col-md-4 col-sm-6 mb-4">
                            {% render_product product %}
                        </div>
                    {% endfor %}
                </div>
                {% include "partials/pagination.html" %}
            {% else %}
                <p class="alert alert-info alert-dismissible fade show nonefound" role="alert">
                    <strong>Oops!</strong> No products found
                    <button type="button" class="close" data-dismiss="alert" aria-label="Close">
                        <span aria-hidden="true">&times;</span>
                    </button>
                </p>
            {% endif %}


        </div>
    </div>
</div>

```
**product.html**
```html
{% load reviews_tags %}
{% load thumbnail %}
{% load i18n %}
{% load display_tags %}
{% load staticfiles %}

{% block product %}

    <div class="card product store_product shadow-sm">
{#        <div class="banner_image">#}
{#            {% if product.banner_image %}#}
{#                <a href="{{ product.get_absolute_url }}">#}
{#                    <img src="{{ product.banner_image.url }}" alt="{{ product.get_title }}"#}
{#                         class="img-fluid" />#}
{#                </a>#}
{#            {% endif %}#}
{##}
{#        </div>#}

        <div class="card-body d-flex flex-column">
            <!-- Content -->
            {% block product_title %}
                <a href="{{ product.get_absolute_url }}" title="{{ product.get_title }}">
                    {#                    <h5 class="card-title">#}
                    {#                        {{ product.get_title }}#}
                    {#                    </h5>#}

                    {% if product.logo %}
                        <img src="{{ product.logo.url }}" alt="{{ product.get_title }}" style="height: 40px !important; width: auto"/>
                    {% endif %}
                </a>
            {% endblock %}
            <div class="short-description text-sm-left flex-grow-1 mt-4" style="color: #888">
                {{ product.short_description|safe }}
            </div>

        </div>
        <div class="card-footer p-0 d-flex flex-column justify-content-end">
            <div>
                {% if product.pricing_detail_link and product.pricing_detail_link != '' %}
                    <a href="{{ product.pricing_detail_link }}" class="d-flex flex-row justify-content-between detailBtn"><span>Product Details</span> <i class="fa fa-caret-right"></i></a>
                {% else %}
                    <a href="{{ product.get_absolute_url }}" class="d-flex flex-row justify-content-between detailBtn"><span>Product Details</span> <i class="fa fa-caret-right"></i></a>
                {% endif %}

            </div>
            <div class="px-4 py-4 d-flex flex-row align-items-center justify-content-between">
                {% if not product.only_ask_for_quote %}
                    <p>
                        {% if product.structure == 'parent' %}
                            <span class="text-uppercase text-muted" style="font-size: 12px; letter-spacing: 1.5px">Starting from</span><br />
                        {% endif %}
                        <span style="font-size: 21px">{% include "catalogue/partials/stock_record.html" with product=product %}</span>
                    </p>

                    <a href="{{ product.get_absolute_url }}" class="btn btn-outline-primary btn-sm btnProductMainAction"><span>View Pricing</span></a>

                {% else %}
                    <p></p>
                    <a class="btn btn-outline-primary btn-sm btnProductMainAction" href="{{ product.ask_for_quote_form_link }}">Request Quote</a>
                {% endif %}
            </div>

        </div>
        {#        <div class="card-footer">#}
        {#            <a href="{{ product.get_absolute_url }}"#}
        {#               title="{{ product.get_title }}" class="d-flex flex-row align-items-center ">#}
        {#                <span class="mr-2">Details</span> <i class="fa fa-caret-right"></i>#}
        {#            </a>#}
        {#        </div>#}
    </div>
{% endblock %}

```