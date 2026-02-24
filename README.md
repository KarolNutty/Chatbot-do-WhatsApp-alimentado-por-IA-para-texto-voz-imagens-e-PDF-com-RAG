Para quem é isso?
Este modelo foi desenvolvido para equipes internas de suporte, especialistas de produto e gestores de conhecimento em empresas de tecnologia que desejam automatizar a ingestão de documentação do produto e viabilizar respostas de perguntas com aprimoramento de recuperação e com IA via WhatsApp.

Qual problema esse fluxo de trabalho está resolvendo?
Os agentes de suporte frequentemente gastam tempo demais pesquisando manualmente em documentação longa, levando a respostas inconsistentes ou atrasadas. Essa solução automatiza a importação, fragmentação e indexação dos manuais de produtos, e então utiliza geração aumentada por recuperação (RAG) para responder às dúvidas dos usuários com precisão e rapidez via IA via mensagens do WhatsApp.

O que esses fluxos de trabalho fazem
Fluxo de Trabalho 1: Ingestão e Indexação de Documentos
Acionado manualmente para importar a documentação do produto do Google Docs.
Divide automaticamente documentos grandes em blocos para busca eficiente.
Gera embeddings vetoriais para cada chunk usando embeddings do OpenAI.
Insere os chunks embutidos e metadados em um armazenamento vetorial Atlas do MongoDB, permitindo uma busca semântica rápida.
Fluxo de Trabalho 2: Consulta e Resposta Impulsionadas por IA via WhatsApp
Escuta mensagens recebidas de usuários do WhatsApp, suportando vários tipos:
Mensagens de texto: Consultas em texto simples dos usuários.
Mensagens de áudio: Notas de voz transcritas em texto para processamento.
Mensagens com imagem: Fotos ou capturas de tela analisadas para fornecer respostas contextuais.
Mensagens de documentos: PDFs, planilhas ou outros arquivos analisados para conteúdo relevante.
Converte consultas recebidas em embeddings vetoriais e realiza busca por similaridade no armazenamento vetorial do MongoDB.
Utiliza o modelo GPT-4o-mini da OpenAI com geração aumentada por recuperação para produzir respostas concisas e conscientes do contexto.
Mantém o contexto da conversa ao longo de múltiplos turnos usando um nó de buffer de memória.
Encaminha diferentes tipos de mensagens para nós de processamento apropriados para maximizar a qualidade da resposta.
Configuração
Configuração de embeddings vetoriais
Autentique o Google Docs e conecte a URL do Google Docs contendo a documentação do produto que você deseja indexar.
Autentique o MongoDB Atlas e conecte a coleção onde você quer armazenar os embeddings vetoriais. Crie um índice de busca nesta coleção para suportar consultas de similaridade vetorial.
Certifique-se de que o nome do índice corresponda ao configurado no n8n (data_index).
Veja o exemplo de modelo de índice de busca do MongoDB abaixo para referência.
Configurando o chat
Autentique o nó WhatsApp com as credenciais da sua conta Meta para ativar o recebimento e envio de mensagens.
Conecte a coleção MongoDB contendo documentação de produto embutida ao nó de Busca Vetorial MongoDB usado para consultas de similaridade.
Configure o prompt do sistema no nó Agente da Base de Conhecimento para refletir o tom da sua empresa, o estilo de resposta e quaisquer regras de negócios, garantindo que ele faça referência à coleção conectada do MongoDB para recuperação de contexto.
Certifique-se
Ambos os nós do MongoDB (em fluxos de ingestão e chat) estão conectados à mesma coleção com:

Um campo de imersão que armazena dados vetoriais,

Campos de metadados relevantes (por exemplo, ID do documento, fonte), e

O mesmo nome do índice vetorial configurado (por exemplo, data_index).

Exemplo de Índice de Busca:
{
"mapeamentos": {
"dynamic": false,
"fields": {
"_id": { "type": "string" },
"text": { "type": "string" },
"embedding": {
"type": "knnVector",
"dimensions": 1536,
"similaridade": "cosseno
},
"source": { "type": "string" },
"doc_id": { "type": "string" }
}
}
}
