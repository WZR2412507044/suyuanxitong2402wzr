<template>
  <el-card class="sy-kapian" shadow="never">
    <template #header>
      <span class="sy-mokuaibiaoti">电子单证防伪验真</span>
    </template>

    <el-form label-width="92px" @submit.prevent>
      <el-form-item label="溯源码">
        <el-input v-model="suyuanMa" placeholder="可选，限定在某溯源码范围内比对" />
      </el-form-item>
      <el-form-item label="待验文件">
        <el-upload
          :auto-upload="false"
          :limit="1"
          :on-change="chuliWenjianBianhua"
          :on-remove="chuliWenjianYichu"
          style="width: 100%"
        >
          <el-button :icon="Upload">选择待验真文件</el-button>
          <span v-if="xuanzhongWenjian" class="wenjianming">{{ xuanzhongWenjian.name }}</span>
        </el-upload>
      </el-form-item>
      <el-form-item>
        <el-button type="primary" :disabled="!xuanzhongWenjian" :loading="heyanZhong" @click="kaishiHeyan">
          验真比对
        </el-button>
      </el-form-item>
    </el-form>

    <el-alert
      v-if="heyanJieguo"
      :type="heyanJieguo.heyanTongguo ? 'success' : 'error'"
      :title="heyanJieguo.xiaoxi"
      show-icon
      :closable="false"
    />

    <el-descriptions v-if="heyanJieguo" class="sy-jianju-shang" :column="1" border>
      <el-descriptions-item label="文件名称">{{ heyanJieguo.shangchuanWenjianming }}</el-descriptions-item>
      <el-descriptions-item label="文件 SHA-256">
        <span class="sy-dengkuan">{{ heyanJieguo.shangchuanHash }}</span>
      </el-descriptions-item>
      <el-descriptions-item label="匹配链上记录数">{{ heyanJieguo.pipeiJilu?.length ?? 0 }} 条</el-descriptions-item>
      <el-descriptions-item v-if="heyanJieguo.pipeiJilu?.length" label="命中区块">
        <div v-for="(jilu, suoyin) in heyanJieguo.pipeiJilu" :key="suoyin" class="sy-dengkuan">
          区块 #{{ jilu.qukuaiSuoyin }} · {{ syDuanHaxi(jilu.qukuaiHash, 12, 8) }} · {{ jilu.huanjieMingcheng || jilu.huanjie }}
        </div>
      </el-descriptions-item>
    </el-descriptions>
  </el-card>
</template>

<script setup>
import { ref } from 'vue';
import { ElMessage } from 'element-plus';
import { Upload } from '@element-plus/icons-vue';
import { heyanDanzhengWenjian } from '../../api/danzhengApi.js';
import { syDuanHaxi } from '../../gongju/syGeshihua.js';

const suyuanMa = ref('');
const xuanzhongWenjian = ref(null);
const heyanZhong = ref(false);
const heyanJieguo = ref(null);

function chuliWenjianBianhua(file) {
  xuanzhongWenjian.value = file.raw || null;
}

function chuliWenjianYichu() {
  xuanzhongWenjian.value = null;
}

async function kaishiHeyan() {
  if (!xuanzhongWenjian.value) {
    ElMessage.warning('请先选择待验真的文件');
    return;
  }
  heyanZhong.value = true;
  try {
    heyanJieguo.value = await heyanDanzhengWenjian(xuanzhongWenjian.value, suyuanMa.value);
    if (heyanJieguo.value.heyanTongguo) {
      ElMessage.success('验真通过：文件指纹与区块链存证一致');
    } else {
      ElMessage.error(heyanJieguo.value.xiaoxi || '验真未通过');
    }
  } catch (err) {
    ElMessage.error(err.message || '验真请求失败');
  } finally {
    heyanZhong.value = false;
  }
}
</script>

<style scoped>
.wenjianming {
  margin-left: 10px;
  font-size: 13px;
  color: var(--sy-cizi);
}
</style>
