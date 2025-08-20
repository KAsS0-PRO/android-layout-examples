1. FrameLayout
Empilha elementos, permitindo sobreposição (ex: texto sobre imagem). Útil para layouts simples com camadas.

2. LinearLayout
Organiza elementos em linha (vertical ou horizontal). Ideal para listas simples e formulários.

3. RelativeLayout
Posiciona elementos relativos uns aos outros (ex: botão à direita do texto). Bom para layouts flexíveis sem muitos níveis.

4. ConstraintLayout
Layout moderno e poderoso que usa restrições para posicionar elementos, reduzindo hierarquia. Melhor para layouts complexos e responsivos.

5. RecyclerView
Exibe listas grandes de forma performática, reutilizando views. Indicado para listas dinâmicas e grandes volumes de dados.

Kotlin nas Activities
Cada Activity carrega seu layout XML. O RecyclerView usa adapter para criar e preencher a lista.
