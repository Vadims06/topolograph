---
description: "Active un Topolograph 3 autoalojado: copie la solicitud de activación, obtenga un código de activación en topolograph.com y péguelo, renuévelo y consérvelo al actualizar."
---

# Activación de un servidor autoalojado

Un Topolograph 3 autoalojado funciona justo después de la instalación. Un código de
activación habilita las funciones que lo necesitan:

| Función | Sin código | Con código |
| --- | --- | --- |
| Carga de LSDB y YAML, grafo, rutas, simulación de fallos, informes | ✅ | ✅ |
| Topología BGP desde un BMP Watcher en modo **Topology only** | ✅ | ✅ |
| Watchers OSPF, IS-IS y BMP con eventos, historial de eventos | ❌ | ✅, hasta 3 Watchers por instalación, sin contar BMP en modo **Topology only** |
| Añadir o cambiar [túneles TE](../analysis/mpls-te-tunnels.md), también en un diagrama YAML | ❌, los túneles almacenados siguen siendo legibles | ✅ |
| Inicio de sesión mediante el proveedor de la organización (OpenID Connect) | ❌ | ✅ |

El servidor no contacta con topolograph.com para esto: usted lleva dos cadenas entre
los dos sitios copiando y pegando, así que también se puede activar un servidor sin
acceso a Internet.

## Obtener e instalar un código

1. En su servidor, inicie sesión como administrador, la cuenta de
   `TOPOLOGRAPH_WEB_API_USERNAME_EMAIL` en `.env`, y abra **Ajustes** →
   **Activación**. Las demás cuentas no ven esta pestaña.
2. Copie la **Solicitud de activación**. Se acepta durante una hora y una sola vez;
   recargue la página para obtener una nueva.
3. En [topolograph.com](https://topolograph.com), inicie sesión con un correo
   confirmado, abra **Ajustes** → **Códigos de activación**, pegue la
   solicitud y pulse **Obtener código de activación**.
4. Copie el código, péguelo en **Código de activación** en su servidor y pulse **Activar**.

La pestaña muestra entonces **Activo hasta** con la fecha final y la lista de funciones.
Ahora [añada un Watcher](../monitoring/index.md) en la página Monitoreo.

## Renovar

Repita los mismos pasos antes de la fecha final. El código nuevo sustituye al
anterior, y los Watchers en ejecución lo toman por sí solos.

Cuando un código caduca, los Watchers se detienen y los túneles ya no se pueden
cambiar. Los grafos, eventos y túneles ya almacenados permanecen en el servidor y se
pueden consultar. Los Watchers continúan después de instalar un código nuevo; los
cambios de la red durante la pausa no están en el historial de eventos.

## Conservar la clave de la instalación

Un código pertenece a una instalación. Su clave se crea en el primer arranque y se
guarda, junto con el código, en el volumen de Docker `activation`. El volumen
sobrevive a `docker compose pull` y `docker compose up -d`. `docker compose down -v`
lo elimina: el servidor tiene entonces una **ID de la instalación** nueva, necesita un
código nuevo y hay que volver a añadir sus Watchers. Haga copia de seguridad del
volumen junto con la base de datos y mantenga la copia en privado.

## Si el código se rechaza

| Mensaje | Qué hacer |
| --- | --- |
| El código de activación está dañado o se emitió para otra versión | Copie de nuevo la cadena completa |
| Este código de activación se emitió para otra instalación | Obtenga un código con la solicitud que muestra este servidor |
| El reloj del servidor está por detrás del código de activación | Ajuste la hora del servidor, por ejemplo con NTP |
| La solicitud de activación ha caducado | Recargue la página Activación y copie la solicitud nueva |

---

**Siguiente:** [Monitoreo en tiempo real →](../monitoring/index.md)
