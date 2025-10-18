# Porque a documentação também necessita de controle de versão?

* A Wiki também é um repositório Git: cada página tem histórico, autor, diff e commit.

* Alinhamento de documentação com o código por release: É possível a Wiki com a mesma tag do código (v1.4.0), ou mantenha diretórios por versão. Assim, quem usa a v1 lê a doc da v1.

* Auditoria e rastreabilidade: comentários de commit e links para issues/PRs mostram por que determinada instrução mudou.

* Rollback de versão: se uma alteração na página quebrar algo, é possivel voltar a versão anterior na doc afetada.

* Colaboração com segurança: ao clonar a Wiki (.wiki.git), você ganha revisões locais e branching antes de push.

* Permalinks estáveis: a Wiki permite links para um commit específico da página; isso congela a doc citada em release notes por exemplo.

* Automação “Docs-as-Code”: é possível editar em Markdown, rodar linters, gerar diagramas (Mermaid/PlantUML) e publicar via pipeline.