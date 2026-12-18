<template>
  <div class="danzhengshangchuan">
    <el-row :gutter="16">
      <el-col :xs="24" :md="10">
        <el-card class="sy-kapian" shadow="never">
          <template #header>
            <span class="sy-mokuaibiaoti">电子单证存证</span>
          </template>
          <el-upload
            drag
            :auto-upload="false"
            :limit="1"
            :on-change="chuliWenjianBianhua"
            :on-remove="chuliWenjianYichu"
            class="shangchuanqu"
          >
            <div class="shangchuan-tishi">
              <div class="shangchuan-tubiao">📄</div>
              <div>拖拽文件到此处，或点击选择</div>
              <div class="shangchuan-fubiaoti">上传后自动计算 SHA-256 存证指纹</div>
            </div>
          </el-upload>
          <el-button
            type="primary"
            class="sy-jianju-shang"
            style="width: 100%"
            :disabled="!xuanzhongWenjian"
            :loading="shangchuanZhong"
            @click="tijiaoCunzheng"
          >
            存证上链
          </el-button>
        </el-card>
      </el-col>

      <el-col :xs="24" :md="14">
        <el-card class="sy-kapian" shadow="never">
          <template #header>
            <div class="sy-mokuaitoubu">
              <span class="sy-mokuaibiaoti">已存证单证列表</span>
              <el-button size="small" @click="jiazaiDanzheng">刷新</el-button>
            </div>
          </template>
          <el-table :data="danzhengLiebiao" class="sy-biaoge-man" height="360">
            <el-table-column prop="danzhengMingcheng" label="单证名称" min-width="160" />
            <el-table-column label="SHA-256 指纹" min-width="180">
              <template #default="{ row }">
                <span class="sy-dengkuan" :title="row.danzhengHash">{{ syDuanHaxi(row.danzhengHash, 12, 8) }}</span>
              </template>
            </el-table-column>
            <el-table-column label="大小" width="90">
              <template #default="{ row }">{{ syGeshihuaWenjianDaxiao(row.wenjianDaxiao) }}</template>
            </el-table-column>
            <el-table-column label="操作" width="90" align="center">
              <template #default="{ row }">
                <el-link type="primary" :href="pinjieXiazaiDizhi(row.danzhengBianhao)" target="_blank">
                  下载
                </el-link>
              </template>
            </el-table-column>
          </el-table>
        </el-card>
      </el-col>
    </el-row>
  </div>
</template>

<script setup>
import { onMounted, ref } from 'vue';
import { ElMessage } from 'element-plus';
import {
  huoquDanzhengLiebiao,
  pinjieXiazaiDizhi,
  shangchuanDanzhengWenjian,
} from '../../api/danzhengApi.js';
import { syDuanHaxi, syGeshihuaWenjianDaxiao } from '../../gongju/syGeshihua.js';

const shangchuanZhong = ref(false);
const xuanzhongWenjian = ref(null);
const danzhengLiebiao = ref([]);

function chuliWenjianBianhua(file) {
  xuanzhongWenjian.value = file.raw || null;
}

function chuliWenjianYichu() {
  xuanzhongWenjian.value = null;
}

async function jiazaiDanzheng() {
  try {
    const jieguo = await huoquDanzhengLiebiao();
    danzhengLiebiao.value = jieguo.shuju || [];
  } catch (err) {
    danzhengLiebiao.value = [];
  }
}

async function tijiaoCunzheng() {
  if (!xuanzhongWenjian.value) {
    ElMessage.warning('请先选择要存证的文件');
    return;
  }
  shangchuanZhong.value = true;
  try {
    const jieguo = await shangchuanDanzhengWenjian(xuanzhongWenjian.value);
    ElMessage.success(`存证成功，SHA-256：${syDuanHaxi(jieguo.shuju?.danzhengHash, 12, 8)}`);
    xuanzhongWenjian.value = null;
    await jiazaiDanzheng();
  } catch (err) {
    ElMessage.error(err.message || '存证失败');
  } finally {
    shangchuanZhong.value = false;
  }
}

onMounted(jiazaiDanzheng);
</script>

<style scoped>
.shangchuan-tishi {
  padding: 12px 0;
}

.shangchuan-tubiao {
  font-size: 32px;
  margin-bottom: 6px;
}

.shangchuan-fubiaoti {
  margin-top: 4px;
  font-size: 12px;
  color: var(--sy-cizi);
}
</style>
