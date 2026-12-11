# Documentação da Central de Estudos — Projeto Industrial

**Projeto:** Central de Estudos — Operação de Sistemas Petroquímicos  
**Endereço público:** https://projetoindustrial.github.io/simulados/  
**Repositório:** https://github.com/projetoindustrial/simulados  
**Hospedagem:** GitHub Pages  
**Idioma da interface:** português brasileiro

## 1. Objetivo

A Central de Estudos é um ambiente de aprendizagem para apoiar a preparação técnica em Operação de Sistemas Petroquímicos. O produto reúne um simulado interativo e uma apostila técnica em PDF. A experiência principal deve ser o estudo ativo: selecionar conteúdo, responder questões, acompanhar o desempenho e revisar dificuldades. A apostila funciona como material de consulta complementar.

## 2. Organização atual do projeto

| Caminho | Finalidade |
|---|---|
| `index.html` | Página de entrada, navegação entre o PDF e o ambiente de estudos e metadados de compartilhamento |
| `simulado.html` | Interface, banco de questões e lógica do simulado atualmente reunidos em um único arquivo |
| `ilustracoes/`, `ilustracoes-v2/` | Ilustrações e dicas visuais das questões (inclui `ilustracoes/originais/`) |
| `favicon.ico`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `manifest.json` | Ícones e manifesto do site instalável |
| `og-image-v2.jpg`, `og-image.png` | Imagem de prévia ao compartilhar o link (a versão JPEG é a referenciada) |
| `robots.txt`, `sitemap.xml` | Orientação para buscadores |
| `social-card.svg` | Arte usada nos metadados de pré-visualização de compartilhamento |
| `assets/treino_turma_v3.pdf` | Apostila técnica em PDF |
| `assets/figuras/` | Pasta de figuras disponibilizadas junto ao material |
| `fontes/` | Materiais-fonte e referências do conteúdo, quando presentes |

**Nota de implementação:** no estado atual, o banco de questões, os estilos e a lógica JavaScript estão concentrados em `simulado.html`. A separação em arquivos independentes é uma melhoria arquitetural recomendada, não uma característica já concluída.

## 3. Conteúdo didático

O arquivo publicado do simulado contém **227 identificadores de questões únicos**: 157 originais e 70 novas. As 70 novas têm imagem de apoio: 65 dicas visuais (`ilustracoes-v2/`), mostradas sob demanda no Estudo livre e na Revisão, e 5 ilustrações (`ilustracoes/`) que só aparecem depois da resposta. As 11 imagens das questões originais ficam em `ilustracoes/originais/`. As imagens são arquivos separados, não mais incorporadas ao HTML. Cada questão é estruturada no código com identificador, categoria, enunciado, alternativas, resposta correta, comentário explicativo e, quando aplicável, imagem.

As categorias cadastradas no código são:

1. Troca térmica: trocadores, torre, caldeira e forno
2. Separação, torres, tanques, reator e válvula
3. Bombas, compressores, ventilador e lubrificação
4. POP, check-list e leitura de gráficos
5. Polimerização
6. Diagramas de fases
7. Balanço de massa
8. Balanço de energia

O conteúdo das questões deve ser preservado durante manutenção e evolução. Alterações didáticas devem ser revisadas contra o material-fonte antes de serem publicadas.

## 4. Recursos presentes no simulado

A implementação contém controles para:

- Seleção de assunto e quantidade de questões.
- Escolha de ordem aleatória ou ordem do banco.
- Modos de estudo, prova e revisão.
- Retomar atividade salva.
- Navegar para questão anterior e próxima.
- Acessar questões pelo mapa numerado.
- Selecionar e limpar alternativas.
- Marcar questões para revisão.
- Refazer a questão atual.
- Reiniciar a atividade.
- Substituir a questão atual.
- Finalizar atividade e apresentar resultados.
- Consultar histórico de atividades.
- Alternar tema visual.
- Ampliar imagens em uma visualização própria.

A existência desses controles no código não equivale, por si só, a homologação em todos os dispositivos. O fluxo completo precisa ser testado em navegador real após cada alteração.

## 5. Como funciona o armazenamento local

O progresso é salvo no armazenamento local do navegador (`localStorage`), sob a chave `pi-study-v2`. A preferência de tema usa a chave `pi-theme`.

Consequências:

- Os dados ficam no navegador e dispositivo usados pelo estudante.
- Não há sincronização automática entre celular e computador.
- Limpar os dados do site ou usar navegação privada pode apagar ou impedir a persistência.
- O estudante deve usar o mesmo navegador e dispositivo para recuperar sua atividade.
- Se o navegador bloquear armazenamento ou não houver espaço disponível, o salvamento pode falhar.

Não inserir dados pessoais ou informações sensíveis no armazenamento local.

## 6. Tecnologias

- **HTML:** estrutura semântica e conteúdo.
- **CSS:** apresentação visual e adaptação a diferentes tamanhos de tela.
- **JavaScript:** interação, seleção e embaralhamento de questões, correção, navegação e persistência local.
- **PDF:** material técnico para leitura e consulta.
- **GitHub Pages:** publicação de arquivos estáticos.

HTML é uma linguagem de marcação; CSS é uma linguagem de estilos; JavaScript é a linguagem de programação usada para implementar o comportamento interativo no navegador. Não é necessário um servidor de aplicação para a versão atual.

## 7. Direção de experiência recomendada

A proposta de evolução é dar protagonismo ao **simulado**, que deve ser o destino principal da página inicial.

### Hierarquia sugerida

1. **Central de Estudos / Simulado** — chamada principal, botão de começar e acesso direto aos modos de estudo.
2. **Como estudar** — explicação curta de estudo livre, prova e revisão.
3. **Seu progresso** — orientação sobre histórico e salvamento local.
4. **Apostila técnica** — recurso complementar, em seção discreta no rodapé ou em link secundário claramente identificado como material de consulta.

A apostila não deve desaparecer: ela continua importante como referência para aprofundamento. O que muda é a hierarquia visual e de navegação. A página inicial deve comunicar primeiro que o visitante chegou a um ambiente de prática e aprendizagem, e não a um leitor de PDF.

### Diretrizes visuais

- Identidade industrial profissional, sem excesso de elementos decorativos.
- Azul-marinho, azul técnico, branco e cinzas neutros.
- Tipografia legível e contraste suficiente.
- Botões de ação claros, com estados de foco visíveis.
- Layout responsivo, priorizando a experiência em celular.
- Enunciados e alternativas com espaçamento confortável.
- Imagens relacionadas às questões com ampliação e texto alternativo.
- Acesso à apostila por link secundário, sem competir com a ação principal.

## 8. Acessibilidade e usabilidade

Critérios que devem ser preservados e verificados:

- Operação por teclado, sem depender exclusivamente de mouse ou toque.
- Foco visível e ordem de tabulação lógica.
- Botões com nomes acessíveis e estados comunicados por tecnologia assistiva.
- Enunciados, alternativas e feedback associados semanticamente.
- Contraste adequado entre texto e fundo.
- Texto alternativo para imagens informativas.
- Mensagens de erro e confirmação compreensíveis.
- Respeito à preferência por movimento reduzido.
- Alvos de toque confortáveis em telas pequenas.
- Não comunicar acerto ou erro apenas por cor.

Recomenda-se validar com teclado, leitor de tela e ferramentas de auditoria automatizada, além de testes manuais.

## 9. Roteiro de testes antes de publicar

### Inicialização
- [ ] Página inicial carrega sem erros.
- [ ] Os modos e categorias aparecem.
- [ ] A quantidade disponível corresponde ao filtro selecionado.
- [ ] Iniciar atividade abre a primeira questão.

### Questões e respostas
- [ ] Cada alternativa pode ser selecionada.
- [ ] A correção e explicação correspondem à questão.
- [ ] Questões com imagem exibem a figura correta.
- [ ] A imagem pode ser ampliada e fechada.
- [ ] Imagem ausente ou inválida apresenta mensagem compreensível.

### Navegação
- [ ] Avançar e voltar funcionam.
- [ ] O mapa abre a questão escolhida.
- [ ] Marcar para revisão e desmarcar funcionam.
- [ ] Refazer questão limpa somente a resposta daquela questão.
- [ ] Substituir questão não duplica questão na mesma atividade.
- [ ] Reiniciar atividade pede confirmação e reinicia o estado esperado.

### Resultados e persistência
- [ ] Finalizar apresenta resultado coerente.
- [ ] Revisão de erros considera as respostas incorretas.
- [ ] Histórico é atualizado.
- [ ] Atualizar a página permite retomar a atividade, quando aplicável.
- [ ] O comportamento em armazenamento bloqueado é informado ao usuário.

### Compatibilidade e publicação
- [ ] Testar em celular e desktop.
- [ ] Testar em pelo menos dois navegadores.
- [ ] Testar navegação por teclado.
- [ ] Verificar console do navegador sem erros.
- [ ] Confirmar links, PDF e imagens.
- [ ] Validar a prévia de compartilhamento em WhatsApp e outras plataformas. Alguns robôs de pré-visualização podem exigir imagem PNG/JPG pública; a presença de metadados Open Graph não garante que todo aplicativo renderize a prévia.

## 10. Manutenção e publicação

1. Trabalhar em uma branch separada para mudanças relevantes.
2. Preservar uma cópia do banco original de questões.
3. Validar sintaxe JavaScript antes de publicar.
4. Conferir quantidade e unicidade dos identificadores de questões.
5. Executar os testes da seção 9.
6. Revisar a alteração e só então integrar à branch `main`.
7. Aguardar a atualização do GitHub Pages e verificar a versão pública.

Como o site é estático, a publicação consiste em disponibilizar os arquivos do repositório pelo GitHub Pages. Não há banco de dados remoto nem autenticação de usuários na arquitetura atual.

## 11. Melhorias técnicas recomendadas

- Separar o banco de questões em `questoes.js`.
- Separar a lógica do simulado em módulos menores.
- Mover os estilos para arquivos CSS próprios.
- Criar testes automatizados para sorteio, correção, navegação e persistência.
- Criar uma rotina de validação do banco para identificar questão sem alternativa, resposta inválida ou imagem quebrada.
- Avaliar exportação/importação de progresso se houver necessidade de transferência entre dispositivos.
- Considerar uma imagem social em PNG/JPG para ampliar compatibilidade de prévias de compartilhamento.

Essas melhorias devem ser implementadas gradualmente, sem alterar enunciados, alternativas, respostas corretas ou explicações sem revisão editorial.

---

**Documento de referência do projeto.** Atualizar esta documentação sempre que a arquitetura, os recursos ou a política de armazenamento forem alterados.
