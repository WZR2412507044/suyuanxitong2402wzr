<template>
  <div class="liuzhuanluru sy-yemian">
    <div class="sy-yemiantoubu">
      <div>
        <h2 class="sy-yemianbiaoti">跨境流转与存证</h2>
        <p class="sy-fubiaoti">供应商建档 → 物流流转 → 海关通关，全程上链存证</p>
      </div>
    </div>

    <el-tabs v-model="dangqianBiaoqian" class="sy-jianju-shang">
      <el-tab-pane label="商品建档" name="jiandang">
        <ShangpinJiandang />
      </el-tab-pane>
      <el-tab-pane label="流转上链" name="liuzhuan">
        <LiuzhuanShanglian />
      </el-tab-pane>
      <el-tab-pane label="单证存证" name="danzheng">
        <Danzhengshangchuan />
      </el-tab-pane>
    </el-tabs>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import ShangpinJiandang from '../components/luru/ShangpinJiandang.vue';
import LiuzhuanShanglian from '../components/luru/LiuzhuanShanglian.vue';
import Danzhengshangchuan from '../components/luru/Danzhengshangchuan.vue';

const dangqianBiaoqian = ref('jiandang');
</script>
