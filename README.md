# app_lints

Shared lint rules for the project.

## Usage

Add to your `pubspec.yaml`:

```yaml
dev_dependencies:
  app_lints:
    path: packages/app_lints
```

Then in your `analysis_options.yaml`:

```yaml
include: package:app_lints/analysis_options.yaml
```

## Custom exclusions

If your package needs custom exclusions (e.g., for generated files):

```yaml
include: package:app_lints/analysis_options.yaml

analyzer:
  exclude:
    - "**.g.dart"
    - "**.mapper.dart"
```
