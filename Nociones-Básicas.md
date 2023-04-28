# Intoducción
Django es un framework que facilita la creación de aplicaciones web sobre python. Trabaja con un esquema MTV (model, Template, View).

Los **modelos **son descripciones de las estructuras de datos que  queremos persistir, por lo general en una base de datos, pero no la única, se suelen guardar en el archivo **models.py**.

Los **Templates** son un conjunto de archivos .html generalmente y se encuentran en la carpeta **Templates**, por lo tanto definien la estructura con la que se mostraran en el navegador los elementos.

Las **Views** son un conjunto de funciones que  reciben como parámetro un request y devuelven un HttpResponse, entregan al navegador un template renderizado con los datos que correspondan.


