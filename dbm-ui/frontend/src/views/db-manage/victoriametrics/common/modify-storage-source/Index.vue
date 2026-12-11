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
  <DbDialog
    v-model:is-show="isShow"
    :esc-close="false"
    :quick-close="false"
    :title="t('修改存储来源集群')"
    width="560">
    <template v-if="isShow">
      <DbForm
        ref="formRef"
        form-type="vertical"
        :model="formData">
        <StorageSourceSelector
          v-model="formData.storage_cluster_ids"
          :initial-options="initialOptions"
          property="storage_cluster_ids"
          required />
      </DbForm>
    </template>
    <template #footer>
      <BkButton
        class="mr-8 w-88"
        :loading="isSubmitting"
        theme="primary"
        @click="handleSubmit">
        {{ t('提交') }}
      </BkButton>
      <BkButton
        class="ml-8 w-88"
        :disabled="isSubmitting"
        @click="handleCancel">
        {{ t('取消') }}
      </BkButton>
    </template>
  </DbDialog>
</template>

<script setup lang="ts">
  import { useI18n } from 'vue-i18n';

  import { useCreateTicket } from '@hooks';

  import { TicketTypes } from '@common/const';

  import DbForm from '@components/db-form/index.vue';

  import StorageSourceSelector from '../storage-source-selector/Index.vue';

  interface Props {
    clusterData: {
      id: number;
      storage_clusters?: {
        cluster_id: number;
        cluster_name: string;
        master_domain: string;
      }[];
    };
  }

  type Emits = (e: 'change') => void;

  const props = defineProps<Props>();
  const emits = defineEmits<Emits>();
  const isShow = defineModel<boolean>('isShow', {
    default: false,
  });

  const { t } = useI18n();

  const formRef = ref<InstanceType<typeof DbForm>>();
  const formData = reactive({
    storage_cluster_ids: [] as number[],
  });

  const initialOptions = computed(() =>
    (props.clusterData.storage_clusters || []).map((item) => ({
      id: item.cluster_id,
      name: item.cluster_name || item.master_domain,
    })),
  );

  const { loading: isSubmitting, run: createTicketRun } = useCreateTicket<{
    cluster_id: number;
    storage_cluster_ids: number[];
  }>(TicketTypes.K8S_VICTORIAMETRICS_UPDATE_STORAGE, {
    isToolbox: false,
    onSuccess() {
      isShow.value = false;
      emits('change');
    },
    successMessage: t('操作提交成功'),
  });

  watch(isShow, (show) => {
    if (show) {
      formData.storage_cluster_ids = initialOptions.value.map((item) => item.id);
    }
  });

  const handleSubmit = async () => {
    await formRef.value!.validate();
    createTicketRun({
      details: {
        cluster_id: props.clusterData.id,
        storage_cluster_ids: [...formData.storage_cluster_ids],
      },
    });
  };

  const handleCancel = () => {
    isShow.value = false;
  };
</script>
