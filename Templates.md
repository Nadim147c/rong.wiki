`rong` uses Go’s `text/template` to render themes from colors extracted from images
or videos. This guide explains how to write and use templates effectively.

> [!NOTE]
> `rong` already has a big enough collection of built-in templates. You can check
> these templates' output by `ls ~/.local/state/rong/`. The source templates can be
> found [here](https://github.com/Nadim147c/rong/tree/main/templates/built-in).

# Basics

Go templates use `{{ ... }}` to embed expressions, variables, or functions.

## Data Context (`.`)

The dot `.` refers to the current context. In `rong`, this includes:

- `.Colors` — a list of all material colors
- `.Image` — the source image or video path
- `.<ColorName>` — individual color values (e.g., `.Background`)

```gotemplate
{{ .Background }}  {{/* Prints a hex color like "RRGGBB" */}}
```

## Comments

Use `{{/* ... */}}` for comments.

```gotemplate
{{/* This is a comment */}}
```

## Loops

Use `range` to iterate over a slice or map.

```gotemplate
{{ range .Colors }}
  {{ .Name.Snake }} = "{{ $value }}"
{{ end }}
```

## Functions

Standard functions like `index`, `print`, and `printf` are supported.
`rong` also adds:

- `upper`, `lower`
- `replace`, `quote`
- `json`

Example:

```gotemplate
{ "image": {{ .Image | json }} }
```

# Template Reference

## Top-Level Fields

| Field Path | Type       | Example Template          | Output Example |
| ---------- | ---------- | ------------------------- | -------------- |
| Image      | `string`   | `{{ .Image }}`            | "material.png" |
| Material   | `Material` | N/A (use sub-fields)      |                |
| Colors     | `[]Color`  | See looping section below |                |

## Material Color Fields (all fields are `ColorValue`)

| Field Name              | Example Template )               | Example Output |
| ----------------------- | -------------------------------- | -------------- |
| Background              | `{{ .Background }}`              | `121212`       |
| Error                   | `{{ .Error }}`                   | `B3261E`       |
| ErrorContainer          | `{{ .ErrorContainer }}`          | `F9DEDC`       |
| InverseOnSurface        | `{{ .InverseOnSurface }}`        | `322F29`       |
| InversePrimary          | `{{ .InversePrimary }}`          | `D0BCFF`       |
| InverseSurface          | `{{ .InverseSurface }}`          | `E4E2E6`       |
| OnBackground            | `{{ .OnBackground }}`            | `E0E0E0`       |
| OnError                 | `{{ .OnError }}`                 | `FFFFFF`       |
| OnErrorContainer        | `{{ .OnErrorContainer }}`        | `410E0B`       |
| OnPrimary               | `{{ .OnPrimary }}`               | `FFFFFF`       |
| OnPrimaryContainer      | `{{ .OnPrimaryContainer }}`      | `3700B3`       |
| OnPrimaryFixed          | `{{ .OnPrimaryFixed }}`          | `21005D`       |
| OnPrimaryFixedVariant   | `{{ .OnPrimaryFixedVariant }}`   | `000000`       |
| OnSecondary             | `{{ .OnSecondary }}`             | `FFFFFF`       |
| OnSecondaryContainer    | `{{ .OnSecondaryContainer }}`    | `1D192B`       |
| OnSecondaryFixed        | `{{ .OnSecondaryFixed }}`        | `332D41`       |
| OnSecondaryFixedVariant | `{{ .OnSecondaryFixedVariant }}` | `4A4458`       |
| OnSurface               | `{{ .OnSurface }}`               | `E0E0E0`       |
| OnSurfaceVariant        | `{{ .OnSurfaceVariant }}`        | `C4C7C5`       |
| OnTertiary              | `{{ .OnTertiary }}`              | `FFFFFF`       |
| OnTertiaryContainer     | `{{ .OnTertiaryContainer }}`     | `31111D`       |
| OnTertiaryFixed         | `{{ .OnTertiaryFixed }}`         | `492532`       |
| OnTertiaryFixedVariant  | `{{ .OnTertiaryFixedVariant }}`  | `633B48`       |
| Outline                 | `{{ .Outline }}`                 | `938F99`       |
| OutlineVariant          | `{{ .OutlineVariant }}`          | `C4C7C5`       |
| Primary                 | `{{ .Primary }}`                 | `BB86FC`       |
| PrimaryContainer        | `{{ .PrimaryContainer }}`        | `6200EE`       |
| PrimaryFixed            | `{{ .PrimaryFixed }}`            | `EADDFF`       |
| PrimaryFixedDim         | `{{ .PrimaryFixedDim }}`         | `D0BCFF`       |
| Scrim                   | `{{ .Scrim }}`                   | `000000`       |
| Secondary               | `{{ .Secondary }}`               | `03DAC6`       |
| SecondaryContainer      | `{{ .SecondaryContainer }}`      | `018786`       |
| SecondaryFixed          | `{{ .SecondaryFixed }}`          | `E8DEF8`       |
| SecondaryFixedDim       | `{{ .SecondaryFixedDim }}`       | `CCC2DC`       |
| Shadow                  | `{{ .Shadow }}`                  | `000000`       |
| Surface                 | `{{ .Surface }}`                 | `121212`       |
| SurfaceBright           | `{{ .SurfaceBright }}`           | `373737`       |
| SurfaceContainer        | `{{ .SurfaceContainer }}`        | `211F26`       |
| SurfaceContainerHigh    | `{{ .SurfaceContainerHigh }}`    | `2B2930`       |
| SurfaceContainerHighest | `{{ .SurfaceContainerHighest }}` | `36343B`       |
| SurfaceContainerLow     | `{{ .SurfaceContainerLow }}`     | `1D1B20`       |
| SurfaceContainerLowest  | `{{ .SurfaceContainerLowest }}`  | `0F0D13`       |
| SurfaceDim              | `{{ .SurfaceDim }}`              | `121212`       |
| SurfaceTint             | `{{ .SurfaceTint }}`             | `BB86FC`       |
| SurfaceVariant          | `{{ .SurfaceVariant }}`          | `49454F`       |
| Tertiary                | `{{ .Tertiary }}`                | `03DAC6`       |
| TertiaryContainer       | `{{ .TertiaryContainer }}`       | `3700B3`       |
| TertiaryFixed           | `{{ .TertiaryFixed }}`           | `FFD8E4`       |
| TertiaryFixedDim        | `{{ .TertiaryFixedDim }}`        | `EFB8C8`       |

## ColorValue Representations

Use these suffixes on any `ColorValue` field (Material fields or Colors elements)

| Representation    | Example Template                   | Output Example              |
| ----------------- | ---------------------------------- | --------------------------- |
| HexRGB            | `{{ .Primary.HexRGB }}`            | `BB86FC`                    |
| TrimmedHexRGB     | `{{ .Error.TrimmedHexRGB }}`       | `B3261E`                    |
| HexRGBA           | `{{ .OnSurface.HexRGBA }}`         | `E0E0E0FF`                  |
| TrimmedHexRGBA    | `{{ .Background.TrimmedHexRGBA }}` | `121212FF`                  |
| RGB               | `{{ .Primary.RGB }}`               | `rgb(187, 134, 252)`        |
| TrimmedRGB        | `{{ .Primary.TrimmedRGB }}`        | `187, 134, 252`             |
| RGBA              | `{{ .Primary.RGBA }}`              | `rgba(187, 134, 252, 255)`  |
| TrimmedRGBA       | `{{ .Primary.TrimmedRGBA }}`       | `187, 134, 252, 255`        |
| LinearRGB         | `{{ .Primary.LinearRGB }}`         | `rgb(0.73, 0.53, 0.99)`     |
| TrimmedLinearRGB  | `{{ .Primary.TrimmedLinearRGB }}`  | `0.73, 0.53, 0.99`          |
| LinearRGBA        | `{{ .Primary.LinearRGBA }}`        | `rgba(0.73, 0.53, 0.99, 1)` |
| TrimmedLinearRGBA | `{{ .Primary.TrimmedLinearRGBA }}` | `0.73, 0.53, 0.99, 1`       |
| Red               | `{{ .Primary.Red }}`               | `187`                       |
| Green             | `{{ .Primary.Green }}`             | `134`                       |
| Blue              | `{{ .Primary.Blue }}`              | `252`                       |
| Alpha             | `{{ .Primary.Alpha }}`             | `255`                       |

# Color Name Cases (for .Colors elements)

| Case   | Example Template     | Output Example |
| ------ | -------------------- | -------------- |
| Snake  | `{{ .Name.Snake }}`  | `on_primary`   |
| Camel  | `{{ .Name.Camel }}`  | `onPrimary`    |
| Kebab  | `{{ .Name.Kebab }}`  | `on-primary`   |
| Pascal | `{{ .Name.Pascal }}` | `OnPrimary`    |

# Colors Looping Example

```gotemplate
{{ range .Colors }}
## {{ .Name.Pascal }} Color
- All cases:
  Snake: `{{ .Name.Snake }}`,
  Camel: `{{ .Name.Camel }}`,
  Kebab: `{{ .Name.Kebab }}`,
  Pascal: `{{ .Name.Pascal }}`
- Formats:
  Hex: {{ .Color.HexRGB }} {{/* Note: .HexRGB is optional */}}
  Trimmed RGB: {{ .Color.TrimmedRGB }}
  RGBA: {{ .Color.RGBA }}
  Linear: {{ .Color.LinearRGB }}
  Components: R={{ .Color.Red }} G={{ .Color.Green }} B={{ .Color.Blue }} A={{ .Color.Alpha }}
{{ end }}
```

# Example Template

```gotemplate
{{/* Rong theme example */}}

primary = "{{ .Primary }}"
background = "{{ .Background }}"
```

# Tips

- Use `{{-` and `-}}` to trim whitespace.
- Run `rong` to test and preview your template.

# Writing Your Own Template

1. **Create a file**
   Save it in the `rong` templates directory:
   `$XDG_CONFIG_HOME/rong/templates/` (usually `~/.config/rong/templates/`)
   File extension must be `.tmpl`
   Example: `~/.config/rong/templates/mytemplate.tmpl`

2. **Write the template**
   Use Go template syntax. Save the file.

3. **Generate the theme**
   Run `rong <image|video>`
   Output will be in `$XDG_STATE_HOME/rong/` (usually `~/.local/state/rong/`)
   The output file will match your template filename, e.g., `mytemplate`

4. **Link it**
   Add an entry in `~/.config/rong/config.toml` to link the theme to your desired
   location. More info: [Configuration](https://github.com/Nadim147c/rong/wiki/Configuration.mdLinking-Generated-Files).

# More

Full Go template documentation:
[https://pkg.go.dev/text/template](https://pkg.go.dev/text/template)
