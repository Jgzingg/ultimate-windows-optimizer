# Ultimate Windows Optimizer (UltOpt)

O UltOpt é uma ferramenta experimental para Windows 10 e 11, com interface em Python e CustomTkinter. Ela reúne ajustes de energia, rede, serviços e aparência do Windows. Foi meu primeiro projeto público no GitHub.

## O que a ferramenta altera

| Área | Exemplos |
| --- | --- |
| Jogos e energia | Ajusta parâmetros TCP e opções de prioridade, Game Bar e plano de energia. |
| Serviços | Permite desativar serviços como SysMain e a fila de impressão. Desativar a fila afeta a impressão. |
| Aparência | Permite desligar animações e transparência. |
| Limpeza e rede | Oferece limpeza de arquivos temporários e do cache DNS. A opção de limpeza de logs apaga registros de eventos do Windows. |

Os comandos ficam em [`core/optimizer.py`](core/optimizer.py). Os efeitos variam conforme a máquina e os ajustes escolhidos.

## Backup e restauração

> [!IMPORTANT]
> Antes de aplicar os ajustes, o UltOpt tenta criar um ponto de restauração e exporta duas chaves do Registro. Se a criação do ponto falhar, a aplicação ainda pode continuar quando as duas exportações forem concluídas.

- As exportações ficam em `%USERPROFILE%\Documents\UltimateOptimizerBackups` e cobrem as chaves `Multimedia\SystemProfile` e `Session Manager\Memory Management`.
- A aba **Backup / Restore** abre a ferramenta de Restauração do Sistema do Windows. Para voltar a um estado anterior por ali, é preciso ter um ponto de restauração disponível.
- Os arquivos `.reg` cobrem somente as chaves exportadas. Serviços desativados, aplicativos removidos e logs apagados ficam fora desse backup.

Consulte a implementação em [`core/backup_manager.py`](core/backup_manager.py).

## Como executar

O projeto tem como alvo Windows 10 ou 11 com Python 3.8 ou posterior. O aplicativo solicita privilégios de administrador pelo UAC.

```powershell
git clone https://github.com/Jgzingg/ultimate-windows-optimizer.git
cd ultimate-windows-optimizer
python -m pip install -r requirements.txt
python main.py
```

## Código e licença

A interface fica em [`ui/app.py`](ui/app.py), e as dependências estão em [`requirements.txt`](requirements.txt). O projeto usa a [licença MIT](LICENSE).
