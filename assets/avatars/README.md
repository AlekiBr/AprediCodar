# Sistema de Avatar Customizável - AprendiCodar

## Estrutura de Pastas

Cada pasta contém os arquivos de imagem PNG para cada parte do avatar:

### 📁 `/bases/`
Base do corpo do personagem (corpo inteiro)
- `male.png` - Corpo masculino
- `female.png` - Corpo feminino
- Tamanho recomendado: 240x300px com fundo transparente

### 📁 `/heads/`
Diferentes tipos de cabeça/cabelo
- `auburn_straight.png` - Cabelo castanho ondulado
- `brown_curly.png` - Cabelo marrom cacheado
- `red_wavy.png` - Cabelo vermelho ondulado
- `blue_short.png` - Cabelo azul curto
- `blonde_long.png` - Cabelo loiro comprido
- Tamanho recomendado: 150x180px com fundo transparente
- Posição: Sobre a base

### 📁 `/accessories/`
Acessórios de cabeça e rosto
- `crown.png` - Coroa
- `headphones_blue.png` - Fones de ouvido azuis
- `glasses.png` - Óculos
- `watch.png` - Relógio inteligente
- Tamanho recomendado: 80x80px com fundo transparente

### 📁 `/armor/`
Roupas e armaduras
- `jacket_red.png` - Jaqueta vermelha
- `jacket_blue.png` - Jaqueta azul
- `sweater_teal.png` - Suéter teal
- `shirt_gray.png` - Camisa cinza
- Tamanho recomendado: 200x250px com fundo transparente

### 📁 `/weapons/`
Armas
- `sword.png` - Espada
- `bow.png` - Arco
- `staff.png` - Cetro mágico
- `daggers.png` - Punhais
- Tamanho recomendado: 120x150px com fundo transparente
- Posição: Mão direita, parte inferior

### 📁 `/shields/`
Escudos e proteção
- `shield_wood.png` - Escudo de madeira
- `shield_metal.png` - Escudo metálico
- `badge_gold.png` - Distintivo ouro
- `shield_crystal.png` - Escudo de cristal
- Tamanho recomendado: 120x150px com fundo transparente
- Posição: Mão esquerda, parte inferior

## Instruções para Adicionar Imagens

1. **Prepare as imagens PNG** com fundo transparente
2. **Organize por tipo** nas respectivas pastas
3. **Nomeie consistentemente** (use nomes em inglês, sem espaços)
4. **Tamanhos recomendados**:
   - Bases: 240x300px
   - Cabeças: 150x180px
   - Acessórios: 80x80px a 120x120px
   - Armas/Escudos: 100x150px a 150x200px

5. **Adicione ao banco de dados** os nomes das imagens disponíveis quando integrar com o backend

## Exemplo de Composição

```
Base (male.png ou female.png)
  ↓
+ Head (auburn_straight.png)
  ↓
+ Accessory (headphones_blue.png)
  ↓
+ Armor (jacket_blue.png)
  ↓
+ Weapon (sword.png)
  ↓
+ Shield (shield_metal.png)
= Avatar completo!
```

## Integração no Frontend

Quando integrar as imagens, a página `perfil.html` usará:

```javascript
const avatarConfig = {
  gender: 'male',
  base: 'male.png',
  head: 'auburn_straight.png',
  helmet: 'headphones_blue.png',
  armor: 'jacket_blue.png',
  weapon: 'sword.png',
  shield: 'shield_metal.png'
};
```

As imagens serão renderizadas em camadas (z-index) para criar o efeito visual final.

## Próximas Etapas

1. ✅ Criar estrutura de pastas
2. ⏳ Adicionar imagens PNG
3. ⏳ Integrar com banco de dados
4. ⏳ Atualizar `perfil.html` para usar imagens
5. ⏳ Adicionar cache e otimização

---

**Data de Criação**: 23/03/2026
**Sprint**: Frontend - Sistema de Avatar
