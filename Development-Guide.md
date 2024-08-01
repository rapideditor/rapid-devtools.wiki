# Development Guide

## Setting Up
1. Install dependencies:
    ```bash
    npm install react react-dom #react
    npm install -D webpack webpack-cli copy-webpack-plugin html-webpack-plugin #bundler and plugins
    npm install -D babel-loader @babel/core @babel/preset-env webpack #to load JSX files
    npm install -D css-loader file-loader style-loader #to load styling and images
    ```

## Making Changes

1. Make your changes in the code.
2. Build and compile extension:
    ```bash
    npm run watch
    ```
2. Reload the extension in Chrome to see the updates.
