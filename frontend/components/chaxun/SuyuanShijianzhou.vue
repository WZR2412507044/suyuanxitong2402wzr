<template>
  <div class="suyuanshijianzhou">
    <el-card class="sy-kapian" shadow="never">
      <template #header>
        <span class="sy-mokuaibiaoti">跨境流转溯源查询</span>
      </template>
      <div class="chaxunhang">
        <el-input
          v-model="suyuanMa"
          placeholder="输入溯源码，如 FTP-2026-0001"
          clearable
          @keyup.enter="chaxun"
        >
          <template #prepend>溯源码</template>
        </el-input>
        <el-button type="primary" :loading="chaxunZhong" @click="chaxun">查询溯源</el-button>
      </div>
    </el-card>

    <template v-if="chaxunJieguo">
      <el-card class="sy-kapian sy-jianju-shang" shadow="never">
        <template #header>
          <div class="sy-mokuaitoubu">
            <span class="sy-mokuaibiaoti">商品档案</span>
            <el-tag :type="chaxunJieguo.lianZhuangtai?.lianYouxiao ? 'success' : 'danger'" size="small">
              链状态：{{ chaxunJieguo.lianZhuangtai?.lianYouxiao ? '校验通过' : '异常' }}
            </el-tag>
          </div>
        </template>
        <el-descriptions :column="2" border>
          <el-descriptions-item label="溯源码">
            <span class="sy-dengkuan">{{ chaxunJieguo.shangpinXinxi?.suyuanMa }}</span>
          </el-descriptions-item>
          <el-descriptions-item label="商品名称">{{ chaxunJieguo.shangpinXinxi?.shangpinMingcheng }}</el-descriptions-item>
          <el-descriptions-item label="原产地">{{ chaxunJieguo.shangpinXinxi?.yuanchandi }}</el-descriptions-item>
          <el-descriptions-item label="规格">{{ chaxunJieguo.shangpinXinxi?.guige }}</el-descriptions-item>
          <el-descriptions-item label="批次号">{{ chaxunJieguo.shangpinXinxi?.piciHao }}</el-descriptions-item>
          <el-descriptions-item label="流转记录数">{{ chaxunJieguo.tongji?.zongJiluShu ?? 0 }} 条</el-descriptions-item>
        </el-descriptions>
      </el-card>

      <el-card class="sy-kapian sy-jianju-shang" shadow="never">
        <template #header>
          <span class="sy-mokuaibiaoti">跨境流转时间轴（{{ chaxunJieguo.shijianzhou?.length || 0 }} 条上链记录）</span>
        </template>
        <el-timeline v-if="chaxunJieguo.shijianzhou?.length">
          <el-timeline-item
            v-for="(shijian, suoyin) in chaxunJieguo.shijianzhou"
            :key="shijian.qukuaiSuoyin + '-' + suoyin"
            :timestamp="syGeshihuaShijian(shijian.shijianchuo)"
            placement="top"
            :type="shijian.qianmingYouxiao === true ? 'primary' : 'danger'"
          >
            <div class="shijian-ka">
              <div class="shijian-toubu">
                <span class="huanjie">{{ shijian.huanjieMingcheng || shijian.huanjie }}</span>
                <el-tag size="small" effect="plain">{{ shijian.jueseMingcheng || shijian.caozuoJuese }}</el-tag>
                <el-tag
                  v-if="shijian.danzhengHash"
                  size="small"
                  type="info"
                  effect="plain"
                >
                  含单证存证
                </el-tag>
              </div>
              <div class="shijian-neirong">
                <div>📍 {{ shijian.didian }}</div>
                <div v-if="shijian.danzhengMingcheng" class="sy-dengkuan">📎 {{ shijian.danzhengMingcheng }} · {{ syDuanHaxi(shijian.danzhengHash, 10, 8) }}</div>
                <div v-if="shijian.beizhu" class="beizhu">备注：{{ shijian.beizhu }}</div>
              </div>
              <div class="shijian-dibu sy-dengkuan">
                区块 #{{ shijian.qukuaiSuoyin }} · {{ syDuanHaxi(shijian.qukuaiHash, 12, 8) }}
                · 签名：{{ shijian.qianmingShuoming || '-' }}
              </div>
            </div>
          </el-timeline-item>
        </el-timeline>
        <el-empty v-else description="该溯源码暂无链上流转记录" />
      </el-card>
    </template>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { ElMessage } from 'element-plus';
import { chaxunSuyuanShijianzhou } from '../../api/suyuanApi.js';
import { syDuanHaxi, syGeshihuaShijian } from '../../gongju/syGeshihua.js';

const suyuanMa = ref('');
const chaxunZhong = ref(false);
const chaxunJieguo = ref(null);

async function chaxun() {
  if (!suyuanMa.value.trim()) {
    ElMessage.warning('请输入溯源码');
    return;
  }
  chaxunZhong.value = true;
  try {
    chaxunJieguo.value = await chaxunSuyuanShijianzhou(suyuanMa.value.trim());
    if (!chaxunJieguo.value.shijianzhou?.length) {
      ElMessage.info('未查询到该溯源号的链上记录');
    }
  } catch (err) {
    chaxunJieguo.value = null;
    ElMessage.error(err.message || '溯源查询失败');
  } finally {
    chaxunZhong.value = false;
  }
}
</script>

<style scoped>
.chaxunhang {
  display: flex;
  gap: 12px;
  align-items: center;
}

.chaxunhang .el-input {
  max-width: 460px;
}

.shijian-ka {
  padding: 6px 0;
}

.shijian-toubu {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.huanjie {
  font-size: 15px;
  font-weight: 600;
  color: var(--sy-zhuzi);
}

.shijian-neirong {
  margin: 6px 0;
  font-size: 13px;
  color: var(--sy-cizi);
  line-height: 1.7;
}

.beizhu {
  font-size: 12px;
}

.shijian-dibu {
  font-size: 12px;
  color: var(--sy-cizi);
}
</style>
