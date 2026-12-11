# PRUEBAS
css
/* La tarjeta apila sus cosas en columna */
.tarjeta {
  display: flex;
  flex-direction: column;
  align-items: flex-start;   /* evita que el botón se estire a todo el ancho */
}

/* El botón */
.boton {
  margin-top: auto;          /* lo empuja abajo del todo */
  padding: 14px 32px;
  border: 2px solid hsl(0, 0%, 95%);   /* mismo color que su fondo, para que en hover no cambie de tamaño */
  border-radius: 30px;
  background-color: hsl(0, 0%, 95%);
  text-decoration: none;
}

/* El color del texto es el de su tarjeta */
.sedanes .boton { color: hsl(31, 77%, 52%); }
.suv .boton     { color: hsl(184, 100%, 22%); }
.lujo .boton    { color: hsl(179, 100%, 13%); }

/* Al pasar el ratón */
.boton:hover {
  background-color: transparent;
  color: hsl(0, 0%, 95%);
}