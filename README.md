# Ritmo — Controle de Estudos

Aplicativo pessoal para acompanhar a preparação para concursos, com foco no uso pelo iPhone. Publicação estática no GitHub Pages, sem cadastro ou servidor.

## Recursos
- Dashboard com gráficos de distribuição do tempo por matéria e acertos/erros.
- Filtros: hoje, ontem, semana, mês, ano e todo o período.
- Cronômetro por matéria e assunto; calcula a duração pela hora real de início e recuperação da sessão.
- Lançamento manual retroativo com data, matéria, assunto, duração e observações.
- Registro de questões por matéria e assunto, informando total e erros; acertos e aproveitamento calculados automaticamente.
- Histórico com edição e exclusão de registros.
- Relatórios por matéria e assunto.
- Exportação e importação de backup JSON.
- PWA instalável e interface responsiva.

## Dados e privacidade
Os dados ficam no armazenamento local do navegador/dispositivo (`localStorage`). Não existe sincronização entre dispositivos. Use a exportação de backup periodicamente para guardar uma cópia. Limpar os dados do Safari pode apagar o histórico local.

## Publicar
No GitHub, acesse **Settings → Pages**, escolha **Deploy from a branch**, selecione `main` e `/(root)`. Depois abra a URL publicada no Safari do iPhone e use **Compartilhar → Adicionar à Tela de Início**.

## Frase de abertura
> A aprovação não acontece por acaso. Ela é construída em cada hora de estudo, em cada questão e em cada dia em que você decide não desistir.
