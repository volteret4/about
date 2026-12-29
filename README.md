# about

Portfolio personal, hecho con Hugo y el tema CareerCanvas.

**[Instalación](#instalación)** · **[Uso](#uso)** · [Documentación](https://volteret4.github.io/docs/proyectos/about/)

## Instalación

Necesitas [Hugo](https://gohugo.io/) en su edición extendida. El tema es un submódulo.

```bash
git clone --recurse-submodules https://github.com/volteret4/about.git && cd about
```

```bash
hugo server
```

Se abre en <http://localhost:1313> (con la ruta que tenga `baseURL`).

## Uso

**Versión pública:** <https://volteret4.github.io/about/>.

El contenido está en `content/` (`about.md`, `experience.md`, `contact.md`) y los datos generales en `hugo.toml`. Al subir a `main`, GitHub Actions publica la web.
