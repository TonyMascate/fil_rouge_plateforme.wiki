user (__id_utilisateur__, firstname, lastname, email, password_hash, inscription_date)

album (__id_album__, title, shared, created_at, #id_utilisateur)

photo (__id_photo__, uuid, size, type_mime, title, created_at, #id_utilisateur)

lien (__id_lien__, token, created_at, expire_at, #album_id)

photo_album (__id_album__, __id_photo__, #id_album, #id_photo)
