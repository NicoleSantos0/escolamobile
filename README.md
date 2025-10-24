#  Escola Mobile

Aplicativo mobile desenvolvido com **Expo** e **React Native** para apoiar a gestão escolar.  
O app facilita o acesso de alunos, professores e coordenadores às informações da escola, permitindo visualizar turmas, atividades, avisos e comunicados de forma rápida e organizada.

---

##  Como executar o projeto

1. Instale as dependências:
```bash
npm install
```
2. Inicie o aplicativo:
```
npx expo start
```

Após executar o comando, você pode abrir o app através de:

- Expo Go (escaneando o QR Code)

- Emulador Android

- Simulador iOS

- Build de desenvolvimento

### Estrutura do Projeto

O código principal está na pasta app/, utilizando file-based routing para facilitar a navegação entre telas.
```
app/
 ├─ index.js        # Tela inicial
 ├─ turma/          # Telas relacionadas a turmas
 ├─ atividades/     # Telas de atividades
 └─ avisos/         # Telas de comunicados
 ```

 ### Resetar o projeto (opcional)

Se quiser reiniciar o projeto do zero:
```
npm run reset-project

```
Esse comando move o código inicial para app-example/ e cria uma nova pasta app/ limpa para desenvolvimento.

### Tecnologias Utilizadas

- Expo

- React Native

- JavaScript / TypeScript

- Expo Router

### Recursos Úteis

- Documentação oficial da Expo

- Guia de Roteamento (Expo Router)

- Tutorial oficial para iniciantes

### Sobre o Projeto

O Escola Mobile faz parte de uma solução educacional voltada para tornar o ambiente escolar mais organizado e acessível.
Professores podem gerenciar turmas e atividades, enquanto alunos têm acesso claro às suas informações acadêmicas — tudo no mesmo aplicativo.

