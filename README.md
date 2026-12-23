# Chronos Pomodoro

Timer Pomodoro feito com React e TypeScript. Você dá nome à tarefa, inicia o ciclo de foco e o app alterna entre foco e descanso.

![Tela do Chronos com o timer rodando](docs/chronos.png)

## Funcionalidades

- Ciclos de foco (25 min), descanso curto (5 min) e descanso longo (15 min), que vem no oitavo ciclo
- Contagem em um Web Worker, separada da interface
- Indicador visual dos ciclos já iniciados
- Tema claro e escuro, salvo no navegador

## Tecnologias

React 19, TypeScript, Vite, CSS Modules e Lucide.

O estado global usa Context API com `useReducer`.

## Como executar

```bash
git clone https://github.com/GustavoRochaH/chronos-tigik.git
cd chronos-tigik/chronos
npm install
npm run dev
```

## Próximos passos

- [ ] Página de histórico de tarefas
- [ ] Página de configurações, para mudar a duração dos ciclos
- [ ] Som ao terminar um ciclo

## Autor

[Gustavo Rocha](https://github.com/GustavoRochaH)
