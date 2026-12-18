<template>
  <div class="suyuanchaxun sy-yemian">
    <div class="sy-yemiantoubu">
      <div>
        <h2 class="sy-yemianbiaoti">扫码溯源与验真</h2>
        <p class="sy-fubiaoti">输入溯源码查看完整跨境流转时间轴，上传单证核验真伪</p>
      </div>
    </div>

    <el-tabs v-model="dangqianBiaoqian" class="sy-jianju-shang">
      <el-tab-pane label="溯源查询" name="chaxun">
        <SuyuanShijianzhou />
      </el-tab-pane>
      <el-tab-pane label="单证验真" name="heyan">
        <DanzhengHeyan />
      </el-tab-pane>
    </el-tabs>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import SuyuanShijianzhou from '../components/chaxun/SuyuanShijianzhou.vue';
import DanzhengHeyan from '../components/chaxun/DanzhengHeyan.vue';

const dangqianBiaoqian = ref('chaxun');
</script>
