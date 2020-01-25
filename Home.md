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

## Плагины Webpack
**html-webpack-plugin** - при сборке создает в директории файл index.html, являющийся точкой входа в приложение
* template - путь к файлу html, который является шаблоном для результирующего файла

`const path = require('path')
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
}`
