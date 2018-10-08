Thread[
"id": int,
"text": string,
"date": datetime,
"title": string,
"autor": autor
]

Autor[
"id":int,
"username": string
]

Comment[
"id" : int
"text": string,
"reply": array of comment or ids,
"autor": autor
]
