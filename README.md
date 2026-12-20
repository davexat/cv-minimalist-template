# Plantilla de CV minimalista en LaTeX

Plantilla de currículum de una columna en A4, en español, pensada para caber en una página. Incluye datos de ejemplo con el alias **John Doe** de un perfil de IA/ML para que veas cómo se usa cada elemento.

📄 [Ver el PDF compilado](main.pdf)

![Vista previa](preview.png)

## Requisitos

- Una distribución de LaTeX (MiKTeX o TeX Live) con `pdflatex`.
- Opcional: `latexmk` para compilar en un solo paso.
- LaTeX 2020 o superior (se usa `\fpeval` en `cv_style.sty`).
- En Overleaf funciona sin instalar nada.

## Cómo compilar

```bash
latexmk -pdf main.tex
```

O bien:

```bash
pdflatex main.tex
```

El resultado es `main.pdf`. En Overleaf: crea un proyecto vacío, sube `main.tex`, `cv_style.sty`, `cv_data.sty` y `skills.txt`, y compila `main.tex`.

El PDF genera texto copiable (ToUnicode) y no corta palabras con guiones, pensado para sistemas ATS.

¿Solo quieres usarla en Overleaf? Descarga el `.zip` de la [última release](https://github.com/davexat/cv-minimalist-template/releases/latest), que contiene únicamente los archivos necesarios.

## Estructura de archivos

| Archivo | Qué contiene |
|---|---|
| `main.tex` | Paquetes, formato de secciones, cabecera con `\header` y **qué entradas se imprimen**. |
| `cv_data.sty` | Paquete local: catálogo de entradas (educación, experiencia, proyectos y certificaciones). |
| `cv_style.sty` | Paquete local: comandos de formato (`\dateditem`, `\cvlist`, `\labeleditem`, `\header`) y `\lettersize`. |
| `skills.txt` | Banco de habilidades en texto plano. No se compila (ver abajo). |
| `main.pdf` | Ejemplo compilado que se publica como muestra. |
| `preview.png` | Vista previa de `main.pdf` para el README (generada con `pdftoppm -png -singlefile -r 120 main.pdf preview`). |

## Cómo personalizar

### 1. Cabecera
En `main.tex`, edita `\header`. Los dos últimos pares son `(URL, texto visible)` para LinkedIn y GitHub.

### 2. Elegir qué entra al CV
`cv_data.sty` trae **más entradas de las que caben** a propósito. En `main.tex` cada sección llama solo a las macros que le sirven al puesto; las demás quedan comentadas con `%`:

```latex
\section{Experiencia}
\expMLAnalyst
\expConsultorIA
% \expDataScientist
```

Para activar una, quita el `%`; para ocultarla, ponlo.

### 3. Añadir una experiencia nueva
Copia un bloque como este en `cv_data.sty` y llámalo desde `main.tex`:

```latex
\newcommand{\expMiPuesto}{%
\dateditem
    {Empresa}%           % institución / empresa
    {Ciudad, País}%      % ubicación
    {Cargo}%             % cargo o stack
    {Ene 2026 -- Presente}% % fechas
    {\cvlist{
        \item \normaltext{Logro concreto con resultado medible.}
    }}%
}
```

Los bullets que se repiten entre entradas se definen una vez y se reutilizan (mira `\bMLExperimentos` en `cv_data.sty`).

### 4. Tamaño de letra
Cambia `\lettersize` en `cv_style.sty` (por defecto `12`). Escala el texto, los títulos y el espaciado.

### 5. Habilidades y `skills.txt`
Las habilidades **no** son comandos en `cv_data.sty`: cambian en cada postulación y crear un comando por skill sería mantenimiento inútil. Se escriben directamente en la sección *Habilidades Técnicas* de `main.tex`, agrupadas con `\labeleditem`.

`skills.txt` es un banco de habilidades de un perfil de IA/ML. No lo usa LaTeX: sirve como lista desde la que tú (o un LLM al que le pegues tu CV y la oferta) eliges las habilidades relevantes para cada puesto.

## Consejos

- Apunta a una página: si se pasa, comenta una entrada o un bullet.
- Ordena cada sección por relevancia para el puesto, no cronológicamente.
- Los enlaces de ejemplo usan `example.com` y `github.com/johndoe`; cámbialos por los reales.
- `main.pdf` se recompila al editar el CV; los auxiliares de LaTeX están en `.gitignore`.

## Licencia

MIT. Consulta [LICENSE](LICENSE).
