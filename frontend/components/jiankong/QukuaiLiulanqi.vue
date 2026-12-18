<template>
  <el-card class="sy-kapian sy-kapian-man sy-jianju-shang" shadow="never">
    <template #header>
      <div class="sy-mokuaitoubu">
        <span class="sy-mokuaibiaoti">区块链账本浏览器</span>
        <el-tag v-if="laiyuanMingcheng" size="small" effect="plain" type="info">
          数据来源：{{ laiyuanMingcheng }}
        </el-tag>
      </div>
    </template>

    <div v-if="jiazaiZhong" class="kongzhuangtai">正在加载区块链账本…</div>

    <el-table
      v-else-if="qukuaiLiebiao.length"
      :data="qukuaiLiebiao"
      class="sy-biaoge-man"
      row-key="index"
    >
      <el-table-column type="expand">
        <template #default="{ row }">
          <div class="xiangqing">
            <pre class="sy-dengkuan">{{ JSON.stringify(row, null, 2) }}</pre>
          </div>
        </template>
      </el-table-column>
      <el-table-column prop="index" label="高度" width="72" align="center" />
      <el-table-column label="区块哈希" min-width="200">
        <template #default="{ row }">
          <span class="sy-dengkuan" :title="row.hash">{{ syDuanHaxi(row.hash, 14, 8) }}</span>
        </template>
      </el-table-column>
      <el-table-column label="上链时间" width="180">
        <template #default="{ row }">{{ syGeshihuaShijian(row.timestamp) }}</template>
      </el-table-column>
      <el-table-column label="数据摘要" min-width="220">
        <template #default="{ row }">{{ shujuZhaiyao(row.data) }}</template>
      </el-table-column>
      <el-table-column prop="nonce" label="Nonce" width="90" align="right" />
    </el-table>

    <div v-else class="kongzhuangtai">暂无区块数据，请确认 3 个链节点已启动</div>
  </el-card>
</template>

<script setup>
import { syDuanHaxi, syGeshihuaShijian } from '../../gongju/syGeshihua.js';

defineProps({
  qukuaiLiebiao: { type: Array, default: () => [] },
  laiyuanMingcheng: { type: String, default: '' },
  lianYouxiao: { type: Boolean, default: true },
  jiazaiZhong: { type: Boolean, default: false },
});

// 将区块数据（字符串或结构化溯源对象）压缩为可读摘要
function shujuZhaiyao(shuju) {
  if (!shuju) return '-';
  if (typeof shuju === 'string') return shuju;
  if (typeof shuju === 'object') {
    const parts = [];
    if (shuju.suyuanMa) parts.push(shuju.suyuanMa);
    if (shuju.huanjieMingcheng) parts.push(shuju.huanjieMingcheng);
    if (shuju.caozuoJuese) parts.push(shuju.caozuoJuese);
    if (parts.length) return parts.join(' · ');
    return JSON.stringify(shuju);
  }
  return String(shuju);
}
</script>

<style scoped>
.kongzhuangtai {
  padding: 40px 0;
  text-align: center;
  color: var(--sy-cizi);
  font-size: 13px;
}

.xiangqing {
  padding: 12px 16px;
  background: rgba(242, 244, 248, 0.7);
  border-radius: 10px;
}

.xiangqing pre {
  margin: 0;
  font-size: 12px;
  line-height: 1.6;
  color: #1d1d1f;
  white-space: pre-wrap;
}
</style>
