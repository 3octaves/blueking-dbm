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
  <TicketInfoTable
    :data="tableData"
    row-key="cluster_id">
    <TicketInfoTableColumn
      col-key="immute_domain"
      :get-copy-value="(row: RowData) => getClusterCopyValue(row.cluster_id)"
      :title="t('集群')">
      <template #default="{ row }: { row: RowData }">
        {{ getClusterValue(row.cluster_id, 'immute_domain') }}
      </template>
    </TicketInfoTableColumn>
    <TicketInfoTableColumn
      col-key="cluster_type_name"
      :title="t('集群类型')">
      <template #default="{ row }: { row: RowData }">
        {{ getClusterValue(row.cluster_id, 'cluster_type_name') }}
      </template>
    </TicketInfoTableColumn>
  </TicketInfoTable>
</template>

<script setup lang="ts">
  import type { UnwrapRef } from 'vue';
  import { useI18n } from 'vue-i18n';

  import TicketModel, { type VictoriaMetrics } from '@services/model/ticket/ticket';

  import { TicketTypes } from '@common/const';

  interface Props {
    ticketDetails: TicketModel<VictoriaMetrics.UpdateStorage>;
  }

  defineOptions({
    name: TicketTypes.K8S_VICTORIAMETRICS_UPDATE_STORAGE,
    inheritAttrs: false,
  });

  const props = defineProps<Props>();

  const { t } = useI18n();

  type ClusterValueKey = 'immute_domain' | 'cluster_type_name';

  const tableData = computed(() =>
    (props.ticketDetails.details.storage_cluster_ids || []).map((cluster_id) => ({ cluster_id })),
  );

  type RowData = UnwrapRef<typeof tableData>[number];

  const getClusterValue = (clusterId: number, key: ClusterValueKey) =>
    props.ticketDetails.details.clusters?.[clusterId]?.[key] || '--';

  const getClusterCopyValue = (clusterId: number) =>
    props.ticketDetails.details.clusters?.[clusterId]?.immute_domain || '';
</script>
