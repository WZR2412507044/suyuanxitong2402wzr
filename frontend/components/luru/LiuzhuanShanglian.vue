<template>
  <el-card class="sy-kapian" shadow="never">
    <template #header>
      <span class="sy-mokuaibiaoti">流转事件上链（Ed25519 角色签名）</span>
    </template>
    <el-form label-width="96px" @submit.prevent>
      <el-form-item label="溯源码">
        <el-input v-model="biaodan.suyuanMa" placeholder="已建档商品的溯源码，如 FTP-2026-0001" />
      </el-form-item>
      <el-form-item label="操作角色">
        <el-select v-model="biaodan.caozuoJuese" placeholder="选择业务方" style="width: 100%">
          <el-option
            v-for="juese in jueseXuanxiangLiebiao"
            :key="juese.juese"
            :label="`${juese.mingcheng}（${juese.jiedianShuoming}）`"
            :value="juese.juese"
          />
        </el-select>
      </el-form-item>
      <el-form-item label="流转环节">
        <el-select v-model="biaodan.huanjie" placeholder="先选角色，再选该角色有权提交的环节" style="width: 100%">
          <el-option
            v-for="huanjie in keyongHuanjie"
            :key="huanjie"
            :label="huanjieMingchengZidian[huanjie] || huanjie"
            :value="huanjie"
          />
        </el-select>
      </el-form-item>
      <el-form-item label="操作地点">
        <el-input v-model="biaodan.didian" placeholder="如 海口综合保税区查验场" />
      </el-form-item>
      <el-form-item label="单证名称">
        <el-input v-model="biaodan.danzhengMingcheng" placeholder="可选，如 报关单.pdf" />
      </el-form-item>
      <el-form-item label="单证指纹">
        <el-input v-model="biaodan.danzhengHash" placeholder="可选，SHA-256 指纹" />
      </el-form-item>
      <el-form-item label="备注">
        <el-input v-model="biaodan.beizhu" type="textarea" :rows="2" placeholder="可选" />
      </el-form-item>
      <el-form-item>
        <el-button type="primary" :loading="tijiaoZhong" @click="tijiaoShijian">
          签名并上链
        </el-button>
      </el-form-item>
    </el-form>

    <el-alert
      v-if="zuijinJieguo"
      :title="`上链成功：区块 #${zuijinJieguo.index}，哈希 ${syDuanHaxi(zuijinJieguo.hash, 12, 8)}`"
      type="success"
      show-icon
      :closable="false"
      class="sy-jianju-shang"
    />
  </el-card>
</template>

<script setup>
import { computed, reactive, ref } from 'vue';
import { ElMessage } from 'element-plus';
import { tijiaoSuyuanShijian } from '../../api/suyuanApi.js';
import { huanjieMingchengZidian, jueseXuanxiangLiebiao } from '../../peizhi/jueseZidian.js';
import { syDuanHaxi } from '../../gongju/syGeshihua.js';

const tijiaoZhong = ref(false);
const zuijinJieguo = ref(null);

const biaodan = reactive({
  suyuanMa: '',
  caozuoJuese: '',
  huanjie: '',
  didian: '',
  danzhengMingcheng: '',
  danzhengHash: '',
  beizhu: '',
});

const keyongHuanjie = computed(() => {
  const peizhi = jueseXuanxiangLiebiao.find((xiang) => xiang.juese === biaodan.caozuoJuese);
  return peizhi ? peizhi.yunxuHuanjie : [];
});

async function tijiaoShijian() {
  if (!biaodan.suyuanMa.trim() || !biaodan.caozuoJuese || !biaodan.huanjie || !biaodan.didian.trim()) {
    ElMessage.warning('溯源码、操作角色、流转环节、操作地点均为必填项');
    return;
  }
  tijiaoZhong.value = true;
  try {
    const jieguo = await tijiaoSuyuanShijian({ ...biaodan });
    zuijinJieguo.value = jieguo.qukuai || null;
    ElMessage.success(`流转事件已通过 [${biaodan.caozuoJuese}] 节点上链`);
  } catch (err) {
    ElMessage.error(err.message || '上链失败');
  } finally {
    tijiaoZhong.value = false;
  }
}
</script>
