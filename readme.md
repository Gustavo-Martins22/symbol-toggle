Switch de Estado com React Native

Um aplicativo simples feito com React Native que alterna entre dois estados visuais ao tocar na imagem.

O projeto usou o useState, TouchableOpacity, Image e mudança dinâmica de estilos.



Funcionalidades

Alterna entre estado ligado e desligado.



Troca a imagem conforme o estado.



Altera a cor de fundo da tela.



Interface simples e responsiva.



Tecnologias usadas

React Native



JavaScript



Hooks



StyleSheet



Estrutura do projeto

bash

📦 projeto

┣ 📂assets

 ┗ 📂pictures

   ┣ symbol-on.png

   ┗ symbol-off.png

 📜App.js

 📜package.json

Como funciona

O projeto utiliza o hook useState para controlar o estado isActive.



Quando isActive é false, a tela exibe a imagem de desligado.



Quando isActive é true, a tela exibe a imagem de ligado.



Ao tocar na imagem, o estado é invertido.



Código principal

jsx

import React, { useState } from 'react';

import { StyleSheet, View, Image, TouchableOpacity } from 'react-native';

import symbolOn from './assets/pictures/symbol-on.png';

import symbolOff from './assets/pictures/symbol-off.png';



export default function App() {

 const \[isActive, setIsActive] = useState(false);



 function handleSymbol() {

  setIsActive(oldValue => !oldValue);

 }



 return (

   <View style={isActive ? styles.containerOn : styles.containerOff}>

    <TouchableOpacity onPress={handleSymbol}>

       <Image source={isActive ? symbolOn : symbolOff} />

     </TouchableOpacity>

  </View>

 );

}



const styles = StyleSheet.create({

; containerOn: {

   flex: 1,

   backgroundColor: '#000000',


   justifyContent: 'center',

 },

 containerOff: {
   
   flex: 1,

   backgroundColor: '#FFFFFF',

  alignItems: 'center',

  justifyContent: 'center',

 },

});

Instalação

Clone o repositório:



bash

git clone https://github.com/seu-usuario/seu-repositorio.git

Acesse a pasta do projeto:



bash

cd seu-repositorio

Instale as dependências:



bash

npm install

Execute o projeto:



bash

npx expo start

Aprendizados

Esse projeto ajuda a praticar:



uso de estado com useState;



eventos de clique/toque;



renderização condicional;



estilização dinâmica no React Native.





