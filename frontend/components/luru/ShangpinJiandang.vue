<template>
  <div class="shangpinjiandang">
    <el-row :gutter="16">
      <el-col :xs="24" :md="10">
        <el-card class="sy-kapian" shadow="never">
          <template #header>
            <span class="sy-mokuaibiaoti">商品批次建档</span>
          </template>
          <el-form label-width="92px" @submit.prevent>
            <el-form-item label="商品编码">
              <el-input v-model="biaodan.shangpinBianma" placeholder="如 SP20260001" />
            </el-form-item>
            <el-form-item label="商品名称">
              <el-input v-model="biaodan.shangpinMingcheng" placeholder="如 澳洲进口成人奶粉" />
            </el-form-item>
            <el-form-item label="原产地">
              <el-input v-model="biaodan.yuanchandi" placeholder="如 澳大利亚" />
            </el-form-item>
            <el-form-item label="规格">
              <el-input v-model="biaodan.guige" placeholder="如 900g/罐" />
            </el-form-item>
            <el-form-item label="批次号">
              <el-input v-model="biaodan.piciHao" placeholder="留空自动生成" />
            </el-form-item>
            <el-form-item label="溯源码">
              <el-input v-model="biaodan.suyuanMa" placeholder="留空自动生成 FTP-年份-序号" />
            </el-form-item>
            <el-form-item>
              <el-button type="primary" :loading="tijiaoZhong" @click="tijiaoJiandang">
                提交建档
              </el-button>
              <el-button @click="chongzhiBiaodan">重置</el-button>
            </el-form-item>
          </el-form>
        </el-card>
      </el-col>

      <el-col :xs="24" :md="14">
        <el-card class="sy-kapian" shadow="never">
          <template #header>
            <div class="sy-mokuaitoubu">
              <span class="sy-mokuaibiaoti">已建档商品档案</span>
              <el-button size="small" @click="jiazaiShangpin">刷新</el-button>
            </div>
          </template>
          <el-table :data="shangpinLiebiao" class="sy-biaoge-man" height="360">
            <el-table-column prop="suyuanMa" label="溯源码" min-width="140">
              <template #default="{ row }">
                <span class="sy-dengkuan">{{ row.suyuanMa }}</span>
              </template>
            </el-table-column>
            <el-table-column prop="shangpinMingcheng" label="商品名称" min-width="150" />
            <el-table-column prop="yuanchandi" label="原产地" width="110" />
            <el-table-column label="建档时间" width="170">
              <template #default="{ row }">{{ syGeshihuaShijian(row.chuangjianShijian) }}</template>
            </el-table-column>
          </el-table>
        </el-card>
      </el-col>
    </el-row>
  </div>
</template>

<script setup>
import { onMounted, reactive, ref } from 'vue';
import { ElMessage } from 'element-plus';
import { chuangjianShangpinDangan, huoquShangpinLiebiao } from '../../api/shangpinApi.js';
import { syGeshihuaShijian } from '../../gongju/syGeshihua.js';

const tijiaoZhong = ref(false);
const shangpinLiebiao = ref([]);

const biaodan = reactive({
  shangpinBianma: '',
  shangpinMingcheng: '',
  yuanchandi: '',
  guige: '',
  piciHao: '',
  suyuanMa: '',
});

async function jiazaiShangpin() {
  try {
    const jieguo = await huoquShangpinLiebiao();
    shangpinLiebiao.value = jieguo.shuju || [];
  } catch (err) {
    shangpinLiebiao.value = [];
  }
}

async function tijiaoJiandang() {
  if (!biaodan.shangpinBianma.trim() || !biaodan.shangpinMingcheng.trim()) {
    ElMessage.warning('商品编码和商品名称为必填项');
    return;
  }
  tijiaoZhong.value = true;
  try {
    const jieguo = await chuangjianShangpinDangan({ ...biaodan });
    ElMessage.success(`建档成功，溯源码：${jieguo.shuju?.suyuanMa}`);
    chongzhiBiaodan();
    await jiazaiShangpin();
  } catch (err) {
    ElMessage.error(err.message || '建档失败');
  } finally {
    tijiaoZhong.value = false;
  }
}

function chongzhiBiaodan() {
  Object.assign(biaodan, {
    shangpinBianma: '',
    shangpinMingcheng: '',
    yuanchandi: '',
    guige: '',
    piciHao: '',
    suyuanMa: '',
  });
}

onMounted(jiazaiShangpin);
</script>
