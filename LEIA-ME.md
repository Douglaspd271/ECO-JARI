# Eco Jari v6 — Guia de configuração

## 1. Criar o banco (Firebase, plano gratuito Spark)
1. Acesse console.firebase.google.com e crie o projeto "eco-jari".
2. Em **Build > Firestore Database**, clique em criar banco (modo produção, região southamerica-east1).
3. Em **Build > Authentication > Sign-in method**, ative **E-mail/senha**.
4. Em **Configurações do projeto > Seus apps > Web (</>)**, registre o app e copie o bloco `firebaseConfig`.

## 2. config.js
Cole os dados do passo 4 no seu `config.js`:

```js
window.ECO_CONFIG = {
  firebase: {
    apiKey: "...",
    authDomain: "...",
    projectId: "...",
    storageBucket: "...",
    messagingSenderId: "...",
    appId: "..."
  }
};
```

## 3. Regras de segurança (obrigatório)
Em **Firestore > Regras**, apague tudo, cole o conteúdo do arquivo `firestore.rules` e clique em **Publicar**.
Isso garante que cidadão só cria denúncia e só a gestão muda o status.

## 4. Cadastrar servidores da Secretaria
1. Em **Authentication > Users > Adicionar usuário**, crie e-mail e senha de cada servidor. Copie o **UID** do usuário.
2. Em **Firestore**, crie a coleção `admins` e um documento com ID = UID, com um campo qualquer (ex.: `nome: "Maria"`).
3. Só quem está em `admins` vê o painel e muda status. Para remover o acesso, apague o documento.

## 5. Publicar o app
Hospede os arquivos (index.html, config.js, manifest, sw.js, icons) em **Firebase Hosting**, Netlify ou GitHub Pages. É necessário HTTPS para câmera e GPS.

## 6. Antes de entregar à Secretaria
- Edite a Política de Privacidade no `index.html` (campos entre colchetes: prazo de guarda e contato do órgão) e peça revisão do jurídico.
- Teste: faça uma denúncia no celular, entre como servidor em outro aparelho e mude o status.
- Limites do plano gratuito do Firebase são suficientes para um piloto. Fotos ficam salvas dentro do banco (reduzidas); para volume grande, migrar para Cloud Storage.

## O que mudou na v6
- Login da gestão (e-mail/senha) e permissões por regra de banco
- Status: aberto, em andamento e limpo, com data da atualização e quem atualizou
- Protocolo por denúncia e lista "Minhas denúncias" para o cidadão acompanhar
- Painel com filtros por status e tipo, tempo médio até a limpeza e relatório CSV
- Aceite da Política de Privacidade (LGPD) e aviso sobre fotos de pessoas/placas
- Limite de envios (1 por minuto, 10 por dia por aparelho) e validação no servidor
- Textos de demonstração só aparecem sem Firebase configurado
