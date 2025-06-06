# SPDX-License-Identifier: GPL-2.0
dtb-$(CONFIG_EXYNOS7904_M20LTE_SWA_OPEN) += exynos/exynos7904-m20lte_swa_open_04.dtb
dtb-$(CONFIG_EXYNOS7904_M30LTE_SWA_OPEN) += \
	exynos/exynos7904-m30lte_swa_open_00.dtb \
	exynos/exynos7904-m30lte_swa_open_01.dtb \
	exynos/exynos7904-m30lte_swa_open_03.dtb \
	exynos/exynos7904-m30lte_swa_open_04.dtb

dtb-$(CONFIG_EXYNOS7885_JACKPOT2LTE_EUR_OPEN) += \
	exynos/exynos7885-jackpot2lte_eur_open_03.dtb \
	exynos/exynos7885-jackpot2lte_eur_open_04.dtb \
	exynos/exynos7885-jackpot2lte_eur_open_05.dtb \
	exynos/exynos7885-jackpot2lte_eur_open_06.dtb \
	exynos/exynos7885-jackpot2lte_eur_open_07.dtb

targets += dtbs
DTB_LIST  := $(dtb-y) $(dtbo-y)
always    := $(DTB_LIST)

dtbs: $(addprefix $(obj)/, $(DTB_LIST))

clean-files := *.dtb*
