O card é bastante simples, é mesmo só para fornecer algo já completo e pronto a usar.
Para esse card uso components do hacs que têm de ter também:
  
[Button card](https://github.com/custom-cards/button-card)

[Stack in card](https://github.com/custom-cards/stack-in-card)


```yaml

type: custom:stack-in-card
title: null
mode: vertical
cards:
  - type: vertical-stack
    title: maquina de lavar roupa
    cards:
      - type: custom:button-card
        entity: sensor.estado_maquina_lavar
        show_name: false
        size: 50%
        show_state: true
        state:
          - value: desligada
            icon: mdi:washing-machine-off
            color: gray
          - value: em lavagem
            icon: mdi:washing-machine
            color: green
            styles:
              card:
                - animation: blink 5s ease infinite
          - value: unavailable
            icon: mdi:washing-machine-alert
            color: red
          - value: '0'
      - type: entities
        entities:
          - entity: sensor.maquina_da_roupa_power
            name: consumo instântaneo
          - entity: sensor.duracao_lavagem
            name: duração ultima lavagem
          - entity: sensor.kwh_lavagem_roupa
            name: Energia gasta ultima lavagem
          - entity: sensor.custo_lavagem_roupa
            name: custo ultima lavagem
```




Deve ser preciso editar os nomes das entidades!



