# Quantum Power 2.0 · Guia de uso

[Início](../README.md) · [Histórico de versões](VERSOES.md) · [Suporte](SUPORTE.md)

> **RC 3.3 em avaliação.** Este guia descreve a versão 2.0 para Windows x64. O download da versão 1.5 oferece recursos diferentes.

## Instalar ou atualizar

1. Confira o número da versão em [Releases](https://github.com/Fidoraimundo-Stark/meliodas-software/releases). Se a versão 2.0 ainda não estiver disponível, aguarde a liberação.
2. Para uma instalação nova, escolha o instalador **Setup** da versão desejada. Para atualizar, confirme nas notas se a versão instalada é compatível com o atualizador.
3. Antes de atualizar, feche o painel pelo **X** e faça uma cópia do histórico e das preferências. Para localizar os dados, pressione **Win + R**, cole `%LOCALAPPDATA%\MeliodasSoftware\QuantumPower` e pressione **Enter**. Copie a pasta para um local seguro.
4. Confira o SHA-256 quando fornecido, execute o instalador e siga as instruções. Se o Windows bloquear um componente, registre o aviso para o suporte e mantenha as proteções ativas.
5. Abra o Quantum Power e confira a versão, o histórico e os sensores. O pacote de avaliação inclui o LibreHardwareMonitor. Alguns sensores dependem de drivers e permissões.

## Configurar a primeira estimativa

| Campo | O que informar | Para que serve |
|---|---|---|
| Potência nominal | Capacidade em W indicada na fonte | Calcular a porcentagem de carga estimada |
| Demais componentes | Estimativa em W de placa-mãe, memória, discos, bombas e ventoinhas | Somar o que fica fora das leituras de CPU e GPU |
| Eficiência | Percentual estimado para a carga em uso | Estimar o consumo na tomada |
| Tarifa | Valor do kWh na conta de energia | Calcular o custo |
| Horas por dia | Tempo médio de uso | Projetar o consumo |

Abra **Minha fonte** ou **Configurações**, preencha os dados conhecidos e salve. Evite contar CPU e GPU duas vezes. Deixe em branco o que desconhecer. A certificação da fonte sozinha não determina a eficiência em cada carga.

## Como ler os números

Se a CPU usa 22 W e a GPU usa 14 W, com 40 W adicionais o sistema soma **76 W**. Com 87% de eficiência, a tomada forneceria aproximadamente **87,4 W**. Mantida essa carga durante oito horas, o consumo estimado seria **0,70 kWh**.

A potência instantânea varia. O histórico soma energia nos períodos cobertos por leituras válidas. Intervalos sem dados podem reduzir o total registrado. Para conferir a energia efetivamente consumida na tomada, use um medidor externo.

## Durante o uso

Minimize para continuar monitorando. Para encerrar, feche pelo **X**. Em **Histórico**, escolha o período e use **Exportar CSV** para guardar uma cópia das medições. Revise os dados antes de compartilhar.
