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
  <DbForm
    ref="formRef"
    class="tag-condition-editor"
    form-type="vertical"
    :model="formModel">
    <DbFormItem
      ref="keyFormItemRef"
      :label="t('标签键')"
      property="tagKey"
      required>
      <DbSelect
        v-model="selectedKey"
        :clearable="false"
        filterable
        :placeholder="t('请选择标签键')"
        @change="handleKeyChange">
        <DbOption
          v-if="invalidSavedKey"
          disabled
          :label="`${invalidSavedKey}（${t('已失效')}）`"
          :value="invalidSavedKey" />
        <DbOption
          v-for="key in validKeyList"
          :key="key"
          :label="key"
          :value="key" />
      </DbSelect>
    </DbFormItem>
    <DbFormItem
      ref="valueFormItemRef"
      :label="t('标签值')"
      property="tagValues"
      required
      :rules="valueRules">
      <DbSelect
        v-model="selectedValues"
        :all-option-id="TAG_ANY_VALUE"
        :all-option-text="t('任意值')"
        :disabled="!selectedKey || isKeyInvalid"
        filterable
        multiple
        multiple-mode="tag"
        :placeholder="t('请选择标签值')"
        :show-all="!!selectedKey && !isKeyInvalid"
        show-select-all
        @change="handleValueChange">
        <template #tag="{ selected }">
          <DbTag
            v-for="item in selected"
            :key="item.value ?? item"
            v-bk-tooltips="{
              disabled: !invalidValues.includes(item.value ?? item),
              content: invalidMessage,
            }"
            :class="{ 'invalid-tag': invalidValues.includes(item.value ?? item) }"
            :closable="!isKeyInvalid"
            @close="() => handleRemoveValue(item.value ?? item)">
            {{ item.value === TAG_ANY_VALUE ? t('任意值') : (item.label ?? item.value ?? item) }}
          </DbTag>
        </template>
        <DbOption
          v-for="value in valueOptions"
          :key="value"
          :disabled="invalidValues.includes(value)"
          :label="value"
          :value="value" />
        <DbOption
          v-for="value in invalidValues"
          :key="`invalid-${value}`"
          disabled
          :label="value"
          :value="value" />
      </DbSelect>
    </DbFormItem>
    <BkAlert
      v-if="invalidMessage"
      class="mt-8"
      theme="warning"
      :title="invalidMessage" />
  </DbForm>
</template>

<script setup lang="ts">
  import { useI18n } from 'vue-i18n';

  import type { MonitorClusterTag } from '@services/model/monitor/monitor-policy';
  import { TAG_ANY_VALUE } from '@services/model/ticket-flow-describe/TicketFlowDescribe';

  import { useClusterTags } from '@views/ticket-center/ticket-flow-settings/hooks/use-cluster-tags';

  interface Props {
    clusterTags?: MonitorClusterTag[];
  }

  type Emits = (e: 'change') => void;

  interface Exposes {
    clearValidate: () => void;
    getValue: () => Promise<MonitorClusterTag[]>;
    reset: () => void;
  }

  interface ValidateRef {
    clearValidate?: () => void;
    validate: () => Promise<unknown>;
  }

  const props = withDefaults(defineProps<Props>(), {
    clusterTags: () => [],
  });
  const emits = defineEmits<Emits>();

  const { t } = useI18n();
  const { getTagId, isLoading, keyValueMap } = useClusterTags();

  const formRef = ref<ValidateRef>();
  const keyFormItemRef = ref<ValidateRef>();
  const valueFormItemRef = ref<ValidateRef>();

  const selectedKey = ref('');
  const selectedValues = ref<string[]>([]);

  const formModel = computed(() => ({
    tagKey: selectedKey.value,
    tagValues: selectedValues.value,
  }));

  const savedKey = computed(() => props.clusterTags[0]?.tag_key ?? '');
  const savedValues = computed<string[]>(() => {
    if (props.clusterTags.some((item) => item.tag_value === TAG_ANY_VALUE)) {
      return [TAG_ANY_VALUE];
    }
    return props.clusterTags.map((item) => item.tag_value);
  });

  const validKeyList = computed(() =>
    Object.keys(keyValueMap.value).sort((a, b) => a.localeCompare(b, 'zh-Hans-CN', { numeric: true })),
  );

  const isSavedKey = computed(() => !!selectedKey.value && selectedKey.value === savedKey.value);

  const isKeyInvalid = computed(() => {
    if (!isSavedKey.value) {
      return false;
    }
    if (props.clusterTags.some((item) => item.is_invalid && item.tag_value === TAG_ANY_VALUE)) {
      return true;
    }
    if (isLoading.value) {
      return false;
    }
    return !Object.prototype.hasOwnProperty.call(keyValueMap.value, selectedKey.value);
  });

  const invalidSavedKey = computed(() => (isKeyInvalid.value ? savedKey.value : ''));

  const invalidValues = computed<string[]>(() => {
    if (!isSavedKey.value || isKeyInvalid.value) {
      return [];
    }
    const explicit = props.clusterTags.flatMap((item) => {
      if (item.invalid_values?.length) {
        return item.invalid_values;
      }
      return item.is_invalid ? [item.tag_value] : [];
    });
    const values = Array.from(new Set(explicit.filter((value) => value !== TAG_ANY_VALUE)));
    if (values.length > 0) {
      return values;
    }
    if (isLoading.value) {
      return [];
    }
    const validValues = keyValueMap.value[selectedKey.value] ?? [];
    return savedValues.value.filter((value) => !validValues.includes(value));
  });

  const invalidMessage = computed(() => {
    if (isKeyInvalid.value) {
      return t('该标签已被删除');
    }
    if (invalidValues.value.length === 0) {
      return '';
    }
    const concreteValues = savedValues.value.filter((value) => value !== TAG_ANY_VALUE);
    if (concreteValues.length > 0 && invalidValues.value.length >= concreteValues.length) {
      return t('标签值均已被删除');
    }
    return t('部分标签值已被删除');
  });

  const valueOptions = computed(() =>
    (keyValueMap.value[selectedKey.value] ?? []).filter((value) => !invalidValues.value.includes(value)),
  );

  const valueRules = [
    {
      trigger: 'change',
      validator: () => {
        if (!selectedKey.value || selectedValues.value.length === 0) {
          return true;
        }
        return invalidMessage.value || true;
      },
    },
  ];

  const handleKeyChange = () => {
    selectedValues.value = [];
    emits('change');
    nextTick(() => valueFormItemRef.value?.clearValidate?.());
  };

  const handleRemoveValue = (value: string) => {
    selectedValues.value = selectedValues.value.filter((item) => item !== value);
    emits('change');
    nextTick(() => valueFormItemRef.value?.validate?.());
  };

  const handleValueChange = () => {
    if (selectedValues.value.includes(TAG_ANY_VALUE)) {
      selectedValues.value = [TAG_ANY_VALUE];
    } else {
      selectedValues.value = selectedValues.value.filter(
        (value) => value !== TAG_ANY_VALUE && !invalidValues.value.includes(value),
      );
    }
    emits('change');
    nextTick(() => valueFormItemRef.value?.validate?.());
  };

  const reset = () => {
    selectedKey.value = savedKey.value;
    selectedValues.value = [...savedValues.value];
    formRef.value?.clearValidate?.();
    keyFormItemRef.value?.clearValidate?.();
    valueFormItemRef.value?.clearValidate?.();
  };

  watch(
    () => props.clusterTags,
    () => reset(),
    { deep: true, immediate: true },
  );

  defineExpose<Exposes>({
    clearValidate: () => {
      formRef.value?.clearValidate?.();
      keyFormItemRef.value?.clearValidate?.();
      valueFormItemRef.value?.clearValidate?.();
    },
    async getValue() {
      await formRef.value?.validate();
      return selectedValues.value.map((value) => ({
        id: getTagId(selectedKey.value, value),
        tag_key: selectedKey.value,
        tag_value: value,
      }));
    },
    reset,
  });
</script>

<style lang="less" scoped>
  .tag-condition-editor {
    padding: 16px;
    background: #f5f7fa;

    .invalid-tag {
      color: #c4c6cc;
      text-decoration: line-through;
    }
  }
</style>
