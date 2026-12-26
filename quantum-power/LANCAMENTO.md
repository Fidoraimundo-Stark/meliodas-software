# Quantum Power 2.0 · Preparação do lançamento

[Início](../README.md) · [Histórico](VERSOES.md)

## Notas propostas para a RC 3.3

A RC 3.3 permite ajustar o intervalo de coleta para monitores externos. A gravação do histórico usa transações para facilitar a recuperação em caso de falha. A versão também corrige tarefas pendentes ao fechar a janela e inclui diagnóstico portátil com retomada.

**Limitações conhecidas** — A disponibilidade dos sensores varia conforme o equipamento. O monitor pode apresentar intervalos sem leitura. O histórico exclui os períodos sem cobertura. A potência na tomada e o custo são estimativas.

## Conferência antes de liberar

Conforme os relatórios de desenvolvimento e homologação disponíveis.

- [x] Executar a suíte de 144 testes automatizados.
- [x] Conferir a atualização da RC 3.2 para a RC 3.3 na máquina de teste e a preservação do histórico.
- [ ] Analisar o diagnóstico real de 24 horas, a virada do dia, a cobertura e as lacunas.
- [ ] Validar a saída com áudio ativo e a gravação final do histórico.
- [ ] Testar instalação limpa, atualização e remoção em outros PCs com Windows 10 e 11 x64.
- [ ] Verificar ambientes sem PawnIO, sensores indisponíveis e monitores externos.
- [ ] Concluir a revisão das licenças, dos recursos visuais e sonoros e dos direitos de redistribuição.
- [ ] Conferir os instaladores da mesma compilação, hashes SHA-256, avisos de terceiros e inventário de componentes.
- [ ] Excluir dados pessoais do pacote de distribuição e documentar requisitos, limitações e versões compatíveis.
- [ ] Obter aprovação para publicar. Após a liberação, testar os downloads antes de atualizar os links do site.
