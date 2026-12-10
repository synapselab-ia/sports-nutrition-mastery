> **DESATIVADO em v2.0.** Documento histórico preservado; não executar este protocolo. Usar ../prompts/README.md.

# NOTEBOOKLM PROTOCOL

## Papel

NotebookLM é ambiente de estudo controlado por fontes; não é a memória canônica nem o árbitro final da verdade científica.

## Pacote padrão por módulo

Cada módulo elegível deve poder gerar um manifesto com:

- `module_id`;
- objetivo de aprendizagem;
- lista de fontes aprovadas;
- prioridade de cada fonte (`CORE`, `SUPPORT`, `CONTRAST`);
- claims principais a compreender;
- controvérsias/limitações a observar;
- perguntas de recuperação;
- perguntas de integração;
- tarefa de crítica de evidência.

## Seleção de fontes

Preferir corpus pequeno o suficiente para ser auditável e amplo o suficiente para representar o estado da evidência. Não inundar o NotebookLM com dezenas de PDFs redundantes.

## Uso recomendado

O estudante deve usar o pacote para:

1. explicar conceitos com base nas fontes;
2. comparar resultados entre estudos;
3. localizar divergências;
4. responder perguntas sem consulta e depois conferir;
5. gerar discussão socrática;
6. praticar crítica metodológica;
7. revisar antes de validação de domínio.

## Regra de autoridade

Se NotebookLM produzir afirmação não rastreável às fontes aprovadas, ela não entra automaticamente no repositório. Claims novos exigem verificação independente e registro adequado.

## Copyright

O GitHub público armazena referências, links e manifestos. Arquivos de terceiros só são versionados quando sua licença permitir redistribuição pública.
