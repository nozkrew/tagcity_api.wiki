Pour avoir un token

    curl -X POST http://localhost/tagcity_api/web/app_dev.php/oauth/v2/token -F "grant_type=password" -F "client_id=1_3bcbxd9e24g0gk4swg0kwgcwg4o8k8g4g888kwc44gcc0gwwk4" -F "client_secret=4ok2x70rlfokc8g0wws8c8kwcokw80k44sg48goc0ok4w0so0k" -F "username=tmaire" -F "password=tmaire"

Pour faire une requete avec le token reçu

    curl -i http://localhost/tagcity_api/web/app_dev.php/info -H "Authorization: Bearer NjdiOTY2ODU2YzExM2VhMWRkMzhkMWYyNzE5MGFhNTA0OWNlOGM1MzlhNzY3NDU2NDE2MDg1ZGE0NzM1ZGVhNA"

Pour utiliser le refresh token

    curl -X POST http://localhost/tagcity_api/web/app_dev.php/oauth/v2/token -F "client_id=1_3bcbxd9e24g0gk4swg0kwgcwg4o8k8g4g888kwc44gcc0gwwk4" -F "client_secret=4ok2x70rlfokc8g0wws8c8kwcokw80k44sg48goc0ok4w0so0k" -F "grant_type=refresh_token" -F "refresh_token=YmQwYzhmMjkyYWQ4YzZjZDMyMzQ3NjRlNjc1ZmZjN2ZjMzQ4ZTY3ZDMzOGFmOGJmMTdlZmE4YjBlZDNiZDFkNA"

Pour lister les points d'interets

    curl -i http://localhost/tagcity_api/web/app_dev.php/poi/list -H "Authorization: Bearer YjY5YTYyYzA5M2RiMmRiNWI0OGU2MjhjMDQ0NjEzZDVhMDVhNjlhZDY5NGRjMmU2MzM2YWJhNTRhMDdiNDQxZQ"

Pour avoir un point d'interet avec l'id

    curl -i http://localhost/tagcity_api/web/app_dev.php/poi/1 -H "Authorization: Bearer YjY5YTYyYzA5M2RiMmRiNWI0OGU2MjhjMDQ0NjEzZDVhMDVhNjlhZDY5NGRjMmU2MzM2YWJhNTRhMDdiNDQxZQ"

Pour avoir le nombre de point par point d’intérêt et par équipe

    curl -i http://localhost/tagcity_api/web/app_dev.php/poi/1/team/1 -H "Authorization: Bearer MzI4OTA0YTJkMzIzNjUwMDYwNDViOGVlYTUyZDVjOTZmMjQ4ZGViNWI2ZDI2M2Q2OTUxZTgzZDgyNzJiZTdmZA"