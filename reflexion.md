\# 💬 Fase 5: Reflexión en pareja



\## 1. ¿Por qué Git puede fusionar automáticamente sin conflicto?

Git compara qué líneas ha cambiado cada uno respecto a la versión original.

Si cada persona modifica líneas distintas que no están pegadas, Git puede juntar los dos cambios sin ayuda.



\## 2. ¿Qué pasa si los dos modifican la misma línea?

Git no sabe con qué versión quedarse, así que para el merge y avisa de un conflicto.

Marca el archivo con <<<<<<<, ======= y >>>>>>>. Hay que editarlo a mano, dejar la versión final y hacer git add y git commit.



\## Nuestro caso

A nosotros nos salió un conflicto porque en la rama-frontend se reescribió el archivo entero.

Como los dos cambiamos las mismas líneas, tuvimos que resolverlo a mano antes de subir el resultado a main.

