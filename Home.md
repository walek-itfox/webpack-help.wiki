## Установка Webpack и Webpack-cli 
В корне проекта выполнить команду `npm install -D webpack webpack-cli`

После установки, в файле package.json добавятся зависимости:
`"devDependencies": {
    "webpack": "^4.41.5",
    "webpack-cli": "^3.3.10"
  }`

## Базовая конфигурация Webpack
В корне проекта создать файл webpack.config.js
`
 
    const path = require('path')
    module.exports = {
        entry: './src/index.js',
        output: {
            filename: 'bundle.js',
            path: path.resolve(__dirname, 'dist')
            }
        }

`    

### Настройки Webpack
* context - абсолютный путь, относительно которого webpack ищет файлы
* entry - главный файл проекта. С данного файла Webpack начинает сборку проекта
* output - объект: 
   * filename - имя файла, в который будет собран весь исходный код 
   * path - директория, в которую будет собираться проект
 
Для сборки проекта необходимо выполнить команду `webpack`

### Несколько точек входа

    const path = require('path')
    
    module.exports = {
      entry: {
        main: './src/index.js',
        header: './src/header.js'
      },
      output: {
        filename: '[name].bundle.js',
        path: path.resolve(__dirname, 'dist')
      }
    }

После сборки в директории dist будут 2 файла: main.bundle.js и header.bundle.js

## Запуск Webpack

В файле package.json в секции scripts прописать скрипты запуска:
* webpack --mode development  -  собирает приложение с неминифицированными файлами
* webpack --mode production  -  собирает приложение с минифицированными файлами
* webpack --mode development --watch  -  следит за изменениями и автоматически пересобирает проект

## Плагины Webpack
**[html-webpack-plugin](https://webpack.js.org/plugins/html-webpack-plugin/)** - при сборке создает в директории файл index.html, являющийся точкой входа в приложение
* template - путь к файлу html, который является шаблоном для результирующего файла
    
const path = require('path')
    const HTMLWebpackPlugin = require('html-webpack-plugin')
    
    module.exports = {
       entry: {
        main: './src/index.js',
        header: './src/header.js'
      },
      output: {
        filename: '[name].[contenthash].js',
        path: path.resolve(__dirname, 'dist')
      },
      plugins: [
        new HTMLWebpackPlugin(
          {
            template: './index.html'
          }
        )
      ]
    }    



**[clean-webpack-plugin](https://webpack.js.org/plugins/)** - очищает директорию dist от ненужных файлов

## Лоадеры Webpack
Webpack по умолчанию собирает только js и json файлы, чтобы собрать другие файлы необходимо описать [правила](https://webpack.js.org/configuration/module/).

    
    module: {
        rules: [
            test: /\.css$/,
            use: ['style-loader', 'css-loader']
        ]
    }
    
* test - регулярное выражение, определяющее к каким типам файлов применимо правило
* use - массив лоадеров, через которые пропускать данные файлы

**css-loader** - позволяет подключать css файлы в js скриптах: `import './styles/style.css'`
