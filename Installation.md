
# Installation Guide

## Prerequisites
Before installing the package, ensure your environment meets the following requirements:
- **PHP**: Version 8.1 or higher
- **Composer**:
- **Dependencies**: The package requires [nikic/php-parser](https://github.com/nikic/PHP-Parser)

---

## Installation Steps

### Step 1: Install via Composer
Run the following command in your project directory to install the package:
```bash
composer require quintenmbusiness/php-ast-code-generation-helper
```

For development purposes, you can install it as a development dependency:
```bash
composer require --dev quintenmbusiness/php-ast-code-generation-helper
```

---

### Step 2: Verify Installation
After installation, verify the package is listed in your `composer.json` file under the `require` or `require-dev` section:
```json
"require": {
    "quintenmbusiness/php-ast-code-generation-helper": "*"
}
```

## Next Steps
- Explore the [Usage Examples](https://github.com/quintenmbusiness/PhpAstCodeGenerationHelper/wiki/Usage-Examples)
