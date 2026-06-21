<template>
  <div class="bg-slate-800 rounded-lg p-4 border border-slate-700">
    <h3 class="text-sm font-bold text-slate-400 mb-3">ADMET 性质预测</h3>
    <div v-if="store.admet" class="space-y-3">
      <div class="grid grid-cols-2 gap-2 text-sm">
        <div class="bg-slate-900 rounded p-2">
          <div class="text-xs text-slate-500">LogP (脂溶性)</div>
          <div class="text-lg font-bold" :class="store.admet.logP > 3 ? 'text-red-400' : 'text-green-400'">{{ store.admet.logP }}</div>
        </div>
        <div class="bg-slate-900 rounded p-2">
          <div class="text-xs text-slate-500">LogS (溶解度)</div>
          <div class="text-lg font-bold text-cyan-400">{{ store.admet.logS }}</div>
        </div>
        <div class="bg-slate-900 rounded p-2">
          <div class="text-xs text-slate-500">蛋白结合率</div>
          <div class="text-lg font-bold text-purple-400">{{ store.admet.proteinBinding }}%</div>
        </div>
        <div class="bg-slate-900 rounded p-2">
          <div class="text-xs text-slate-500">生物利用度</div>
          <div class="text-lg font-bold" :class="store.admet.bioavailability > 50 ? 'text-green-400' : 'text-orange-400'">{{ store.admet.bioavailability }}%</div>
        </div>
      </div>
      <div class="bg-slate-900 rounded p-3 text-sm">
        <div class="flex justify-between mb-1"><span class="text-slate-500">毒性评估</span><span :class="store.admet.toxicity.includes('高') ? 'text-red-400' : store.admet.toxicity.includes('中') ? 'text-orange-400' : 'text-green-400'">{{ store.admet.toxicity }}</span></div>
        <div class="flex justify-between mb-1"><span class="text-slate-500">代谢稳定性</span><span :class="store.admet.metabolicStability === '稳定' ? 'text-green-400' : store.admet.metabolicStability === '中等' ? 'text-orange-400' : 'text-red-400'">{{ store.admet.metabolicStability }}</span></div>
        <div class="flex justify-between"><span class="text-slate-500">Lipinski五规则</span><span :class="store.admet.ruleOfFive ? 'text-green-400' : 'text-red-400'">{{ store.admet.ruleOfFive ? '✓ 通过' : '✗ 违反' }} ({{ store.admet.violations }})</span></div>
      </div>
    </div>
    <div v-else class="text-slate-500 text-sm">选择分子查看ADMET</div>

    <div v-if="store.admet && store.categoryAverage" class="mt-4">
      <h4 class="text-xs font-bold text-slate-500 mb-2">同类别水平对照 · {{ store.currentMolecule?.category }} · 样本 {{ store.categoryAverage.count }}</h4>
      <div class="space-y-3">
        <div class="bg-slate-900 rounded p-3">
          <div class="flex justify-between items-center mb-2 text-xs">
            <span class="text-slate-500">LogP (脂溶性)</span>
            <div class="flex items-center gap-2">
              <span :class="store.admet.logP > 3 ? 'text-red-400' : store.admet.logP > 1 ? 'text-yellow-400' : 'text-green-400'">当前: <b>{{ store.admet.logP }}</b></span>
              <span class="text-slate-500">|</span>
              <span class="text-slate-400">均值: {{ store.categoryAverage.avgLogP }}</span>
              <span v-if="store.admet.logP < store.categoryAverage.avgLogP" class="text-green-400 text-sm">↑</span>
              <span v-else-if="store.admet.logP > store.categoryAverage.avgLogP" class="text-red-400 text-sm">↓</span>
              <span v-else class="text-slate-500 text-sm">→</span>
            </div>
          </div>
          <div class="relative h-6 bg-slate-800 rounded">
            <div class="absolute top-0 left-0 h-full rounded bg-gradient-to-r from-green-900/40 via-yellow-900/40 to-red-900/40" style="width:100%"></div>
            <div class="absolute top-0 h-full w-0.5 bg-cyan-400 z-10" :style="{ left: Math.max(0, Math.min(100, ((store.categoryAverage.avgLogP + 3) / 8) * 100)) + '%' }">
              <div class="absolute -top-4 left-1/2 -translate-x-1/2 text-[9px] text-cyan-400 whitespace-nowrap">均值</div>
            </div>
            <div class="absolute top-0 h-full w-0.5 bg-white z-20" :style="{ left: Math.max(0, Math.min(100, ((store.admet.logP + 3) / 8) * 100)) + '%' }">
              <div class="absolute -bottom-4 left-1/2 -translate-x-1/2 text-[9px] text-white whitespace-nowrap">当前</div>
            </div>
          </div>
          <div class="flex justify-between mt-4 text-[10px] text-slate-600">
            <span>-3</span><span>-1</span><span>1</span><span>3</span><span>5</span>
          </div>
        </div>

        <div class="bg-slate-900 rounded p-3">
          <div class="flex justify-between items-center mb-2 text-xs">
            <span class="text-slate-500">LogS (溶解度)</span>
            <div class="flex items-center gap-2">
              <span :class="store.admet.logS > 0 ? 'text-green-400' : store.admet.logS > -4 ? 'text-yellow-400' : 'text-red-400'">当前: <b>{{ store.admet.logS }}</b></span>
              <span class="text-slate-500">|</span>
              <span class="text-slate-400">均值: {{ store.categoryAverage.avgLogS }}</span>
              <span v-if="store.admet.logS > store.categoryAverage.avgLogS" class="text-green-400 text-sm">↑</span>
              <span v-else-if="store.admet.logS < store.categoryAverage.avgLogS" class="text-red-400 text-sm">↓</span>
              <span v-else class="text-slate-500 text-sm">→</span>
            </div>
          </div>
          <div class="relative h-6 bg-slate-800 rounded">
            <div class="absolute top-0 left-0 h-full rounded bg-gradient-to-r from-red-900/40 via-yellow-900/40 to-green-900/40" style="width:100%"></div>
            <div class="absolute top-0 h-full w-0.5 bg-cyan-400 z-10" :style="{ left: Math.max(0, Math.min(100, ((store.categoryAverage.avgLogS + 6) / 8) * 100)) + '%' }">
              <div class="absolute -top-4 left-1/2 -translate-x-1/2 text-[9px] text-cyan-400 whitespace-nowrap">均值</div>
            </div>
            <div class="absolute top-0 h-full w-0.5 bg-white z-20" :style="{ left: Math.max(0, Math.min(100, ((store.admet.logS + 6) / 8) * 100)) + '%' }">
              <div class="absolute -bottom-4 left-1/2 -translate-x-1/2 text-[9px] text-white whitespace-nowrap">当前</div>
            </div>
          </div>
          <div class="flex justify-between mt-4 text-[10px] text-slate-600">
            <span>-6</span><span>-4</span><span>-2</span><span>0</span><span>2</span>
          </div>
        </div>

        <div class="bg-slate-900 rounded p-3">
          <div class="flex justify-between items-center mb-2 text-xs">
            <span class="text-slate-500">蛋白结合率</span>
            <div class="flex items-center gap-2">
              <span class="text-purple-400">当前: <b>{{ store.admet.proteinBinding }}%</b></span>
              <span class="text-slate-500">|</span>
              <span class="text-slate-400">均值: {{ store.categoryAverage.avgProteinBinding }}%</span>
              <span v-if="store.admet.proteinBinding < store.categoryAverage.avgProteinBinding" class="text-green-400 text-sm">↑</span>
              <span v-else-if="store.admet.proteinBinding > store.categoryAverage.avgProteinBinding" class="text-red-400 text-sm">↓</span>
              <span v-else class="text-slate-500 text-sm">→</span>
            </div>
          </div>
          <div class="relative h-6 bg-slate-800 rounded">
            <div class="absolute top-0 left-0 h-full rounded bg-gradient-to-r from-green-900/40 via-yellow-900/40 to-red-900/40" style="width:100%"></div>
            <div class="absolute top-0 h-full w-0.5 bg-cyan-400 z-10" :style="{ left: store.categoryAverage.avgProteinBinding + '%' }">
              <div class="absolute -top-4 left-1/2 -translate-x-1/2 text-[9px] text-cyan-400 whitespace-nowrap">均值</div>
            </div>
            <div class="absolute top-0 h-full w-0.5 bg-white z-20" :style="{ left: store.admet.proteinBinding + '%' }">
              <div class="absolute -bottom-4 left-1/2 -translate-x-1/2 text-[9px] text-white whitespace-nowrap">当前</div>
            </div>
          </div>
          <div class="flex justify-between mt-4 text-[10px] text-slate-600">
            <span>0%</span><span>25%</span><span>50%</span><span>75%</span><span>100%</span>
          </div>
        </div>

        <div class="bg-slate-900 rounded p-3">
          <div class="flex justify-between items-center mb-2 text-xs">
            <span class="text-slate-500">生物利用度</span>
            <div class="flex items-center gap-2">
              <span :class="store.admet.bioavailability > 50 ? 'text-green-400' : 'text-orange-400'">当前: <b>{{ store.admet.bioavailability }}%</b></span>
              <span class="text-slate-500">|</span>
              <span class="text-slate-400">均值: {{ store.categoryAverage.avgBioavailability }}%</span>
              <span v-if="store.admet.bioavailability > store.categoryAverage.avgBioavailability" class="text-green-400 text-sm">↑</span>
              <span v-else-if="store.admet.bioavailability < store.categoryAverage.avgBioavailability" class="text-red-400 text-sm">↓</span>
              <span v-else class="text-slate-500 text-sm">→</span>
            </div>
          </div>
          <div class="relative h-6 bg-slate-800 rounded">
            <div class="absolute top-0 left-0 h-full rounded bg-gradient-to-r from-red-900/40 via-yellow-900/40 to-green-900/40" style="width:100%"></div>
            <div class="absolute top-0 h-full w-0.5 bg-cyan-400 z-10" :style="{ left: store.categoryAverage.avgBioavailability + '%' }">
              <div class="absolute -top-4 left-1/2 -translate-x-1/2 text-[9px] text-cyan-400 whitespace-nowrap">均值</div>
            </div>
            <div class="absolute top-0 h-full w-0.5 bg-white z-20" :style="{ left: store.admet.bioavailability + '%' }">
              <div class="absolute -bottom-4 left-1/2 -translate-x-1/2 text-[9px] text-white whitespace-nowrap">当前</div>
            </div>
          </div>
          <div class="flex justify-between mt-4 text-[10px] text-slate-600">
            <span>0%</span><span>25%</span><span>50%</span><span>75%</span><span>100%</span>
          </div>
        </div>

        <div class="bg-slate-900 rounded p-3 text-xs">
          <div class="flex justify-between items-center mb-2">
            <span class="text-slate-500">Lipinski五规则</span>
            <div class="flex items-center gap-2">
              <span :class="store.admet.ruleOfFive ? 'text-green-400' : 'text-red-400'">当前: <b>{{ store.admet.ruleOfFive ? '✓ 通过' : '✗ 违反' }}</b></span>
              <span class="text-slate-500">|</span>
              <span class="text-slate-400">类别通过率: {{ Math.round(store.categoryAverage.ruleOfFivePassRate * 100) }}%</span>
            </div>
          </div>
          <div class="relative h-3 bg-slate-800 rounded overflow-hidden">
            <div class="absolute top-0 left-0 h-full bg-green-600/60 rounded-l" :style="{ width: (store.categoryAverage.ruleOfFivePassRate * 100) + '%' }"></div>
          </div>
          <div class="flex justify-between mt-1 text-[10px] text-slate-600">
            <span>0%</span>
            <span>{{ Math.round(store.categoryAverage.ruleOfFivePassRate * 100) }}% 通过</span>
            <span>100%</span>
          </div>
        </div>
      </div>
    </div>

    <div v-if="store.similarMolecules.length > 0" class="mt-4">
      <h4 class="text-xs font-bold text-slate-500 mb-2">相似分子 (Tanimoto)</h4>
      <div class="space-y-1">
        <div v-for="mol in store.similarMolecules" :key="mol.id" @click="store.selectMolecule(mol)" class="cursor-pointer flex items-center justify-between bg-slate-900 rounded p-2 hover:bg-slate-700 transition">
          <span class="text-sm text-slate-200">{{ mol.name }}</span>
          <span class="text-xs font-bold" :style="{ color: mol.similarity > 60 ? '#22c55e' : mol.similarity > 30 ? '#eab308' : '#94a3b8' }">{{ mol.similarity }}%</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { useMoleculeStore } from '../store/molecule'
const store = useMoleculeStore()
</script>
