# Django orqali yangiliklar web-site
>     py -m venv myenv
>     myenv\Scripts\activate.bat
>     py -m pip freeze > requirements.txt
>     py -m pip install django
>     django-admin --version
>     django-admin startproject myproject
>     cd myproject
>     py manage.py runserver
>     CTRL+C
>     py manage.py startapp myapp
>     mkdir templates, static, media
#### Yangiliklar site ni modelni tuzib olamiz
>     from django.db import models
>     from django.utils import timezone
>     from django.contrib.auth.models import User
>     from django.urls import reverse
>     class PublishedManager(models.Manager):
>       def get_queryset(self):
>         return super().get_queryset()\
>                     .filter(status=Post.Status.PUBLISHED)
>     class Post(models.Model):
>         class Status(models.TextChoices):
>             DRAFT = 'DF', 'Draft'
>             PUBLISHED = 'PB', 'Published'
>         title = models.CharField(max_length=250)
>         slug = models.SlugField(max_length=250, unique_for_date='publish')
>         author = models.ForeignKey(User,
>         on_delete=models.CASCADE,
>         related_name='blog_posts')
>         body = models.TextField()
>         publish = models.DateTimeField(default=timezone.now)
>         created = models.DateTimeField(auto_now_add=True)
>         updated = models.DateTimeField(auto_now=True)
>         status = models.CharField(max_length=2, choices=Status.choices, default=Status.DRAFT)
>         class Meta:
>             ordering = ['-publish']
>             indexes = [
>             models.Index(fields=['-publish']),
>             ]
>         def __str__(self):
>           return self.title
>         def get_absolute_url(self):
>           return reverse('blog:post_detail',args=[self.publish.year,
>                                                   self.publish.month,
>                                                   self.publish.day,
>                                                   self.slug])

#### urlsni yaratamiz
>     from django.urls import path
>     from .views import post_list,post_detail
>
>     app_name = 'blog'
>
>     urlpatterns = [
>        path('',post_list, name='post_list'),
>        path('<int:year>/<int:month>/<int:day>/<slug:post>/',post_detail,name='post_detail'),
>     ]

#### views yaratamiz
>      from django.shortcuts import render, get_object_or_404
>      from .models import Post
>      from django.core.paginator import Paginator, EmptyPage, PageNotAnInteger
>      def post_list(request):
>         post_list = Post.published.all() 
>         paginator = Paginator(post_list, 3)
>         page_number = request.GET.get('page')
>         try:
>            posts = paginator.page(page_number)
>         except PageNotAnInteger:
>            posts = paginator.page(1)
>         except EmptyPage:
>            posts = paginator.page(paginator.num_pages)
>         return render(request, 'post/list.html', {'posts': posts})

>      def post_detail(request, year, month, day, post):
>         post = get_object_or_404(Post, status=Post.Status.PUBLISHED,
>                                        slug=post,
>                                        publish__year=year,
>                                        publish__month=month,
>                                        publish__day=day)
>         return render(request, 'blog/post/detail.html', {'post': post})


*  pagination.html
>       <div class="pagination">
>          <span class="step-links">
>            {% if page.has_previous %}
>              <a href="?page={{ page.previous_page_number }}">Previous</a>
>            {% endif %}

>
>          <span class="current">
>              Page {{ page.number }} of {{ page.paginator.num_pages }}.
>          </span>
>            {% if page.has_next %}
>               <a href="?page={{ page.next_page_number }}">Next</a>
>            {% endif %}
>          </span>
>        </div>

* list.html 
>       {% extends "blog/base.html" %}
>
>       {% block title %}My Blog{% endblock %}
>       {% block content %}
>       <h1>My Blog</h1>
>         {% for post in posts %}
>         <h2>
>           <a href="{{ post.get_absolute_url }}"> {{ post.title }} </a>
>         </h2>
>         <p class="date">Published {{ post.publish }} by {{ post.author }}</p>
>         {{ post.body|truncatewords:30|linebreaks }}
>       {% endfor %}
>          {% include "pagination.html" with page=posts %}
>       {% endblock %}
* base.html
>     {% load static %}
>     <!DOCTYPE html>
>     <html>
>       <head>
>        <title>{% block title %}{% endblock %}</title>
>        <link href="{% static "css/blog.css" %}" rel="stylesheet">
>       </head>
>      <body>
>      <div id="content">
>         {% block content %}
>         {% endblock %}
>      </div>
>      <div id="sidebar">
>        <h2>My blog</h2>
>        <p>This is my blog.</p>
>      </div>
>     </body>
>    </html>