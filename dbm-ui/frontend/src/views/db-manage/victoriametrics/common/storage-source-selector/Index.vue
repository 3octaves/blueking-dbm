<!--
 * TencentBlueKing is pleased to support the open source community by making 蓝鲸智云-DB管理系统(BlueKing-BK-DBM) available.
 *
 * Copyright (C) 2017-2023 THL A29 Limited, a Tencent company. All rights reserved.
 *
 * Licensed under the MIT License (the "License"); you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at https://opensource.org/licenses/MIT
 *
 * Unless required by applicable law or agreed to in writing, software distributed under the License is distributed
 * on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for
 * the specific language governing permissions and limitations under the License.
-->
<template>
  <FormItemWithHint
    class="storage-source-selector-form-item"
    :label="t('存储来源集群')"
    :model="modelValue"
    :property="property"
    :required="required"
    :rules="rules">
    <DbSelect
      :disabled="disabled"
      filterable
      :input-search="false"
      :loading="loading"
      multiple
      multiple-mode="tag"
      :placeholder="placeholderText"
      :remote-method="handleRemoteMethod"
      :value="modelValue"
      @change="handleChange">
      <DbOption
        v-for="item in options"
        :key="item.id"
        :label="item.name"
        :value="item.id" />
    </DbSelect>
    <template #hint>
      {{ t('使用所选标准集群的全部 vmstorage 节点') }}
    </template>
  </FormItemWithHint>
</template>

<script setup lang="ts">
  import { useI18n } from 'vue-i18n';
  import { useRequest } from 'vue-request';

  import { getVictoriametricsClusterList } from '@services/source/victoriametricsCluster';

  import { ClusterTypes } from '@common/const';

  import FormItemWithHint from '@components/form-item-with-hint/Index.vue';

  interface Props {
    bizId?: number;
    disabled?: boolean;
    /** 回显时后端返回已选集群，避免候选项分页导致已选标识丢失 */
    initialOptions?: {
      id: number;
      name: string;
    }[];
    placeholder?: string;
    /** 外层 DbForm 的校验字段路径 */
    property: string;
    required?: boolean;
  }

  type Emits = (e: 'change', value: number[]) => void;

  const props = withDefaults(defineProps<Props>(), {
    bizId: undefined,
    disabled: false,
    initialOptions: () => [],
    placeholder: undefined,
    required: true,
  });
  const emits = defineEmits<Emits>();
  const modelValue = defineModel<number[]>({
    default: () => [],
  });

  const { t } = useI18n();

  const searchKeyword = ref('');
  const clusterList = shallowRef<ServiceReturnType<typeof getVictoriametricsClusterList>['results']>([]);

  const placeholderText = computed(() => props.placeholder || t('请选择存储来源集群'));
  const rules = computed(() =>
    props.required
      ? [
          {
            message: t('请选择集群'),
            trigger: 'change',
            validator: (value: number[]) => Array.isArray(value) && value.length > 0,
          },
        ]
      : [],
  );

  const options = computed(() => {
    const list = clusterList.value
      .filter((item) => item.cluster_type === ClusterTypes.K8S_VICTORIAMETRICS_CLUSTER && item.isStorageClbEnabled)
      .map((item) => ({
        id: item.id,
        name: item.cluster_name || item.master_domain,
      }));
    const existingIds = new Set(list.map((item) => item.id));
    const selected = props.initialOptions.filter((item) => !existingIds.has(item.id));
    return [...selected, ...list];
  });

  const { loading, run: fetchClusterList } = useRequest(getVictoriametricsClusterList, {
    manual: true,
    onSuccess(data) {
      clusterList.value = data.results;
    },
  });

  const loadOptions = () => {
    if (props.disabled) {
      clusterList.value = [];
      return;
    }
    fetchClusterList({
      bk_biz_id: props.bizId || window.PROJECT_CONFIG.BIZ_ID,
      limit: 100,
      name: searchKeyword.value || undefined,
      offset: 0,
      type: ClusterTypes.K8S_VICTORIAMETRICS_CLUSTER,
    });
  };

  const handleRemoteMethod = (keyword: string) => {
    searchKeyword.value = keyword.trim();
    loadOptions();
  };

  const handleChange = (value: number[]) => {
    modelValue.value = value;
    emits('change', value);
  };

  watch([() => props.bizId, () => props.disabled], () => {
    modelValue.value = [];
    loadOptions();
  });

  onMounted(() => {
    loadOptions();
  });
</script>

<style lang="less" scoped>
  .storage-source-selector-form-item {
    &.is-error {
      :deep(.dbm-select-tag),
      :deep(.dbm-select-input-box) {
        border-color: #ea3636;
        transition: all 0.15s;
      }
    }
  }
</style>
