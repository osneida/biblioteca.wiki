**index**
* api/v1/catalogos?include=editorial,ejemplares,autores
* api/v1/catalogos?include=editorial,ejemplares,autores&sort=-id&select=id,titulo,isbn
* api/v1/catalogos?sort=-id
* api/v1/catalogos?include=autores,editorial&filters[isbn]=Libro isbn
* api/v1/catalogos?include=autores,editorial&filters[id][in][]=5&filters[id][in][]=6
* api/v1/catalogos?include=autores,editorial&filters[id][in]=5,6,7,8
* api/v1/catalogos?include=autores,editorial&filters[id][>=]=8
* api/v1/catalogos?include=ejemplares&filters[titulo][like]=libro
* api/v1/catalogos?filters[titulo][not_like]=libro

**show**
* api/v1/catalogos/16?include=ejemplares,autores
* api/v1/catalogos/16?include=ejemplares,autores&select=id,titulo,tipo_documento
* api/v1/catalogos/11?include=editorial,ejemplares,autores