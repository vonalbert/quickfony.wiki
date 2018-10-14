# Master
In master branch there are the most recent updates.

Master will contain an empty symfony application with docker setup. It has minimal improvements in configuration loading, but it's almost the same as running `composer create-project symfony/website-skeleton`.

It serve as a base to develop the different versions.

# Versions
This project will come in different flavours that can be used as a starting point to develop the different types of web application.

## Base
The base version will contain an empty homepage and a basic user class with registration, login and password reset.
The admin section will be developed using sonata admin bundle with user management already implemented.

## Shop
The shop version goal is to speed up setup and development of ecommerce projects. It will have:
* user system with different entities for customers and admins
* catalog management with base product entities, multi-level categories, dynamic attributes for products, orders and so on...
* admin section that integrates the following things

## CMS
The cms version will be a template for a symple dynamic website.