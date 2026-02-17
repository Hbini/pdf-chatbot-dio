# PDF Chatbot DIO - Desafio Microsoft Certification Challenge 5

![GitHub](https://img.shields.io/github/license/Hbini/pdf-chatbot-dio)
![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Status](https://img.shields.io/badge/Status-Em%20Desenvolvimento-yellow)

## 📋 Descrição

Chatbot interativo que responde com base em conteúdo de PDFs. Sistema com IA generativa, embeddings e buscas vetorizadas. Este é o desafio final do **Microsoft Certification Challenge 5 (DP-100)** na plataforma **DIO**.

O projeto implementa um sistema inteligente capaz de:
- ✅ Carregar e processar arquivos PDF
- ✅ Extrair informações relevantes dos documentos
- ✅ Criar embeddings vetoriais para busca semântica
- ✅ Responder perguntas com base no conteúdo carregado
- ✅ Manter contexto conversacional

## 🎯 Objetivos do Desafio

1. **Carregue arquivos PDF** contendo informações relevantes para seu estudo ou projeto
2. **Implemente um sistema de busca vetorial** para indexar e recuperar informações dos PDFs
3. **Utilize inteligência artificial para gerar respostas** baseadas no conteúdo dos documentos carregados
4. **Desenvolva um chat interativo** onde seja possível realizar perguntas e obter respostas contextuais fundamentadas nos arquivos

## 🏗️ Estrutura do Projeto

```
pdf-chatbot-dio/
├── inputs/                    # Pasta com arquivos de entrada (PDFs e textos)
├── outputs/                   # Pasta com saídas geradas
├── src/                       # Código-fonte principal
├── notebooks/                 # Notebooks Jupyter para exploração
├── requirements.txt           # Dependências do projeto
├── .gitignore                 # Arquivos a ignorar no Git
├── README.md                  # Este arquivo
└── LICENSE                    # Licença do projeto
```

## 💡 Conceitos Abordados

### IA Generativa
- Modelos de linguagem natural (NLP)
- Processamento de linguagem natural
- Geração de texto contextual

### Embeddings Vetoriais
- Converteão de texto em vetores numéricos
- Representação semântica de documentos
- Buscas por similaridade

### Buscas Vetorizadas
- Índices vetoriais (FAISS, Pinecone)
- Recuperação de informação (Information Retrieval)
- Busca k-nearest neighbors (KNN)

### Arquitetura do Chatbot
1. **Ingestão de PDFs**: Leitura e processamento de documentos
2. **Chunking**: Divisão de texto em segmentos pequenos
3. **Embedding**: Converte cada chunk em um vetor
4. **Indexação**: Armazenamento de vetores em índice
5. **Retrieval**: Busca de chunks relevantes
6. **Geração**: Resposta baseada em chunks recuperados

## 🔧 Tecnologias Utilizadas

- **Python 3.8+**: Linguagem principal
- **Langchain**: Framework para LLMs
- **OpenAI API**: Modelos de IA
- **Azure**: Serviços de cloud
- **FAISS**: Índice vetorial
- **PDF Processing**: PyPDF2, pdfplumber
- **Machine Learning**: Scikit-learn, NumPy, Pandas

## 📁 Pasta `inputs/`

Con tém os arquivos de entrada para o chatbot:

```
inputs/
├── sentencas.txt              # Sentenças de exemplo
├── documentos_exemplo.pdf     # PDFs de entrada
└── dados/                     # Dados adicionais
```

## 📊 Insights e Aprendizados

### Principais Descobertas

1. **Processamento de Texto**
   - Normalização de texto melhora significativamente a qualidade das buscas
   - Remover stopwords reduz ruído nos embeddings

2. **Embeddings**
   - Embeddings de dimensão alta (384-768) oferecem melhor qualidade
   - Cosine similarity é mais eficaz que distance euclidiana para textos

3. **Chunking**
   - Tamanho ideal de chunks: 256-512 tokens
   - Overlap entre chunks melhora contexto

4. **Retrieval**
   - Top-K retrieval com K=5-10 geralmente suficiente
   - Combinar BM25 + semantic search melhora resultados

5. **Generatão**
   - Prompt engineering crucial para respostas relevantes
   - Context window limitado requer seleção cuidadosa de chunks

## 🚀 Possibilidades de Evolução

- [ ] **Multi-modal**: Adicionar suporte a imagens e tabelas
- [ ] **Persistência**: Salvar embeddings em banco de dados
- [ ] **Autenticação**: Sistema de usuários e permissões
- [ ] **Interface Web**: Frontend com Streamlit ou Flask
- [ ] **API REST**: Expor funcionalidades via API
- [ ] **Monitoramento**: Logging e métricas de performance
- [ ] **Fine-tuning**: Adaptar modelos para domínios específicos
- [ ] **Suporte Multi-língue**: Processamento em diversos idiomas
- [ ] **Cache Inteligente**: Armazenar consultas frequentes
- [ ] **Feedback Loop**: Melhoria contínua com feedback do usuário

## 📚 Referências

### Documentação Oficial
- [Langchain Documentation](https://python.langchain.com/)
- [OpenAI API Reference](https://platform.openai.com/docs/api-reference)
- [Azure Cognitive Services](https://learn.microsoft.com/en-us/azure/cognitive-services/)
- [FAISS Documentation](https://github.com/facebookresearch/faiss)

### Artigos e Recursos
- RAG (Retrieval-Augmented Generation) Papers
- Semantic Search Best Practices
- LLM Prompt Engineering Guide

## 🤝 Como Contribuir

1. Faça um Fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📝 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## ✨ Autor

- **Hernane Bini (Hbini)**
  - GitHub: [@Hbini](https://github.com/Hbini)
  - DIO: [Meu Perfil DIO](https://web.dio.me/users/hernane-bini)
  - LinkedIn: [Perfil LinkedIn](https://linkedin.com/in/hernane-bini/)

## 🙏 Agradecimentos

- DIO (Digital Innovation One) pela plataforma e desafios
- Microsoft pelos recursos e certificações
- Comunidade open-source pelos ferramentas utilizadas

---

**Última atualização**: Fevereiro 17, 2026

**Status**: Em desenvolvimento | **Versão**: 0.1.0
