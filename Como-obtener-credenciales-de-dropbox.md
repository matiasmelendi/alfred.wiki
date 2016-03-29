Abrimos una consola de padrino.  
`padrino c`

Creamos una sesión de dropbox usando el app key y app secret que obtenemos de dropbox (Ir a [https://www.dropbox.com/developers/apps](https://www.dropbox.com/developers/apps) y seleccionar la aplicación que queremos autorizar y en los detalles vamos a ver el app_key y el app_secret).  
`session=DropboxSession.new(DROPBOX_APP_KEY, DROPBOX_APP_SECRET)`

Pedimos el request token (acá vienen ambos, key y secret).  
`session.get_request_token`

Pedimos la url que nos autoriza a pedir el access token.  
`session.get_authorize_url`

Copiamos la url que nos devuelve y la pegamos en el navegador, damos enter, autorizamos a la aplicación.  
`session.get_access_token`

Hecho! Ya tenemos todas las claves necesarias para levantar Alfred con Dropbox como storage gateway :tada: :smile: :tada: .  

Para más información [https://www.dropbox.com/developers-v1/core/docs](https://www.dropbox.com/developers-v1/core/docs)