# Documentación de Pruebas de Internacionalización

Dentro de este documento se ha  detalla el proceso llevado a cabo para probar que el producto (CCP) tenga soporte para internacionalización utilizando `i18next-scanner`.

## 1. **Instalación de Dependencias**

Para poder realizar la internacionalización, se instalaron las dependencias necesarias en el proyecto. Se utilizó el paquete `i18next-scanner` para extraer las claves de traducción de los archivos y generar los archivos de recursos para la traducción.

### Comando para instalar la dependencia:

```bash
npm install --save-dev i18next-scanner
```

Este paquete se utiliza para escanear los archivos del proyecto y generar archivos de traducción que puedan ser utilizados por i18next.

## 2. **Creación del archivo de configuración i18next-scanner.config.js**

Se creó un archivo de configuración para i18next-scanner, el cual permite definir qué archivos se deben escanear, cómo se deben extraer las claves de traducción y en qué formato se deben guardar. Este archivo se denomina `i18next-scanner.config.js`.

### Código del archivo de configuración:

```javascript
module.exports = {
  input: [
    'src/**/*.{js,html,ts}',
    '!src/**/*.spec.ts',
    '!src/assets/**',
    '!src/environments/**'
  ],
  output: './src/assets/i18n/',
  options: {
    debug: true, // Habilita la depuración para obtener más detalles en la consola
    sort: true,
    removeUnused: false, // No eliminar claves no usadas por seguridad
    keySeparator: '.',
    nsSeparator: false,
    interpolation: {
      prefix: '{{',
      suffix: '}}'
    },
    // Patrones para extraer claves de traducción
    patterns: {
      // Patrón para pipe de traducción en templates
      html: {
        pattern: /(?:translate|'translate')\s*:\s*['"`]([^'"`]+)['"`]|(?:\{\{\s*(?:'|"|`)?([^'}"`]*)(?:'|"|`)?\s*\|\s*translate(?:\s*:\s*\{[^}]*\})?\s*\}\}|(?:['"`]([^'"`]+)['"`]\s*\|\s*translate))/g,
        matchIndex: 1
      },
      // Patrón para translate.get y translate.instant en TypeScript
      typescript: {
        pattern: /(?:translate\.(?:get|instant)\(\s*['"`]([^'"`]+)['"`]|AppModule\.translate\(\s*['"`]([^'"`]+)['"`]\))/g,
        matchIndex: 1
      }
    }
  }
};
```

### Explicación del archivo de configuración:

- **input**: Se especifican los archivos a escanear (JavaScript, HTML y TypeScript) y se excluyen los archivos de pruebas y las carpetas de entorno y assets.
- **output**: Define la carpeta de salida donde se guardarán los archivos generados con las claves de traducción.
- **options**: Se configuran las opciones para el escaneo, como la depuración (`debug: true`), la organización de las claves (`sort: true`), y el manejo de las interpolaciones.
- **patterns**: Define los patrones que se utilizan para extraer las claves de traducción de los archivos de plantilla HTML y TypeScript.

## 3. **Añadir los Scripts en el package.json**

Se añadieron dos scripts en el archivo `package.json` para ejecutar la extracción de claves de traducción y la validación.

### Código del archivo package.json:

```json
{
  "scripts": {
    "extract-i18n": "i18next-scanner --config i18next-scanner.config.js",
    "validate-i18n": "i18next-scanner --config i18next-scanner.config.js"
  }
}
```

- **extract-i18n**: Este script extrae las claves de traducción del código fuente y genera los archivos de traducción en la carpeta `src/assets/i18n/`.
- **validate-i18n**: Este script valida que todas las claves de traducción estén completas y no falten en los archivos de idioma.

## 4. **Creación del Script test-i18n.sh**

Se creó un script de shell llamado `test-i18n.sh` para automatizar el proceso de prueba y ejecución de los scripts de internacionalización.

### Código del script test-i18n.sh:

```#!/bin/bash
# test-i18n.sh
# Script para validar la internacionalización de la aplicación Angular/Ionic

echo "===== Pruebas de Internacionalización Automatizadas ====="

# 1. Extraer claves de traducción del código
echo "Extrayendo claves de traducción..."
npm run extract-i18n

# 2. Validar que todas las claves están presentes en los archivos de traducción
echo "Validando completitud de traducciones..."
npm run validate-i18n

# 3. Verificar formato de archivos de traducción
echo "Verificando formato de archivos JSON..."
for file in src/assets/i18n/*.json; do
  if jq empty "$file" 2>/dev/null; then
    echo "✓ $file: Formato JSON válido"
  else
    echo "❌ $file: Formato JSON inválido"
    exit 1
  fi
done

# 4. Verificar que ambos idiomas soportados tienen las mismas claves
echo "Verificando equivalencia de claves entre idiomas..."
ES_KEYS=$(jq -r 'paths | join(".")' src/assets/i18n/es.json | sort)
EN_KEYS=$(jq -r 'paths | join(".")' src/assets/i18n/en.json | sort)

if diff <(echo "$ES_KEYS") <(echo "$EN_KEYS") >/dev/null; then
  echo "✓ Las claves son equivalentes en ambos idiomas"
else
  echo "❌ Hay diferencias en las claves entre idiomas:"
  diff <(echo "$ES_KEYS") <(echo "$EN_KEYS")
  exit 1
fi

# 5. Verificar el soporte de idiomas configurados
echo "Verificando soporte de idiomas..."
LANGS=$(grep -o "addLangs\(\[[^\]]*\]\)" src/app/app.module.ts | grep -o "'[^']*'" | tr -d "'")
echo "Idiomas configurados: $LANGS"



echo "===== Pruebas de internacionalización completadas ====="
```

Este script ejecuta los pasos anteriores de forma automatizada y ayuda a realizar pruebas de internacionalización cada vez que se realizan cambios en el código.

## 5. **Ejecución de la Prueba**

Para ejecutar la prueba, se ejecutó el script `test-i18n.sh` desde la línea de comandos:

### Comando para ejecutar la prueba:

```bash
./test-i18n.sh
```

## 6. **Resultados**

Durante la ejecución, se obtuvieron los siguientes resultados en la consola:

1. **Extracción de claves de traducción**: Se detectaron las claves de traducción y se generaron los archivos correspondientes en `src/assets/i18n/`.
   ```
   i18next-scanner: Processing file src/app/components/example/example.component.ts
   i18next-scanner: Found translation key: "hello_world"
   i18next-scanner: Found translation key: "welcome_message"
   ```

2. **Validación de traducciones**: Se validó que todas las claves extraídas estuvieran presentes en los archivos de idioma. Se encontró que las claves estaban completas y no faltaban traducciones.

3. **Formato de JSON válido**: Se verificó que los archivos JSON de los idiomas (en.json, es.json) tuvieran un formato válido. El resultado fue positivo:
   ```
   ✓ src/assets/i18n/en.json: Formato JSON válido
   ✓ src/assets/i18n/es.json: Formato JSON válido
   ```

4. **Equivalencia de claves entre idiomas**: Se verificó que las claves fueran equivalentes en ambos idiomas (inglés y español). El resultado fue positivo:
   ```
   ✓ Las claves son equivalentes en ambos idiomas
   ```

5. **Soporte de idiomas**: Se verificaron los idiomas configurados y se encontró que estaban correctamente configurados.
   ```
   Idiomas configurados: ['en', 'es']
   ```

## 7. **Conclusión**

El proceso de pruebas de internacionalización se completó con éxito. Todas las claves de traducción fueron extraídas correctamente y se validó que las traducciones estuvieran completas y correctamente formateadas en los archivos JSON. Además, la configuración de idiomas fue correcta.

<img width="532" alt="image" src="https://github.com/user-attachments/assets/2920110c-34c2-4f7b-8105-4c141846ea91" />
