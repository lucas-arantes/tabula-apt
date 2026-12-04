# Repositório de pacotes do Tabula

Aqui ficam os pacotes do [Tabula](https://github.com/lucas-arantes/tabula-os) no formato do APT. O GitHub Pages publica estes arquivos em <https://lucas-arantes.github.io/tabula-apt/>, e é dali que os computadores com Tabula recebem as correções dos pacotes do próprio Tabula. As atualizações do Debian continuam vindo do Debian.

Cada linha de versão (0.3, 0.4...) tem sua própria pasta em `dists/`. Um computador na 0.3 recebe as correções da 0.3 e só passa para a 0.4 quando alguém decide atualizar.

Os arquivos são gerados pelo [workflow APT](https://github.com/lucas-arantes/tabula-os/blob/main/.github/workflows/apt.yml) do repositório principal, a cada versão marcada. Não edite nada à mão: os índices são assinados, e uma mudança feita aqui invalida a assinatura.

---

This is the APT repository of Tabula, a Linux distribution for Brazilian schools. The [APT workflow](https://github.com/lucas-arantes/tabula-os/blob/main/.github/workflows/apt.yml) in the main repository generates and signs these files, so please don't edit them by hand.
