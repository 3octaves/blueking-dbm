<template>
  <div class="targets-display">
    <template v-if="!props.row.isChild">
      <span>{{ t('业务下全部对象') }}</span>
    </template>
    <template v-else-if="segments.length === 0">
      <span>--</span>
    </template>
    <template v-else>
      <DbTag
        class="target-mode-tag"
        size="small"
        theme="info">
        {{ modeText }}
      </DbTag>
      <span class="target-condition-text">
        <span
          v-for="(segment, index) in segments"
          :key="index"
          :class="{ 'invalid-value': segment.invalid }"
          >{{ segment.text }}</span
        >
      </span>
      <DbTag
        v-if="statusText"
        v-bk-tooltips="{ content: statusTooltip }"
        class="condition-status-tag"
        size="small"
        theme="danger">
        {{ statusText }}
      </DbTag>
    </template>
  </div>
</template>

<script setup lang="ts">
  import { useI18n } from 'vue-i18n';

  import MonitorPolicyModel from '@services/model/monitor/monitor-policy';
  import { TAG_ANY_VALUE } from '@services/model/ticket-flow-describe/TicketFlowDescribe';

  import { MonitorTargetLevel } from '@common/const';

  interface Props {
    row: MonitorPolicyModel;
  }

  interface Segment {
    invalid?: boolean;
    text: string;
  }

  const props = defineProps<Props>();

  const { t } = useI18n();

  const commonOptions = [
    { id: 'eq', name: 'in' },
    { id: 'neq', name: 'not in' },
    { id: 'include', name: 'like' },
    { id: 'exclude', name: 'not like' },
    { id: 'reg', name: 'regex' },
    { id: 'nreg', name: 'nregex' },
  ];
  const promqlOptions = [
    { id: '=', name: 'in' },
    { id: '!=', name: 'not in' },
    { id: '=~', name: 'like' },
    { id: '!~', name: 'not like' },
  ];
  const optionMap = Object.fromEntries(commonOptions.concat(promqlOptions).map((item) => [item.id, item.name]));

  const modeText = computed(() =>
    props.row.targetMode === MonitorPolicyModel.TargetMode.TAG ? t('按集群标签') : t('按对象条件'),
  );

  const objectSegments = computed<Segment[]>(() => {
    const targetItems = props.row.targets
      .filter((item) => item.level === MonitorTargetLevel.CLUSTER)
      .map((item) => item.rule);
    const customItems = props.row.custom_conditions.map((item) => ({
      key: item.key,
      method: item.method,
      value: item.value,
    }));
    const conditions = targetItems
      .concat(customItems)
      .filter((item) => item.value.length > 0)
      .map((item) => `${item.key} ${optionMap[item.method]} ${item.value.join(',')}`);
    return conditions.map((text, index) => ({
      text: `${index > 0 ? '；' : ''}${text}`,
    }));
  });

  const tagSegments = computed<Segment[]>(() => {
    const tags = props.row.cluster_tags;
    if (tags.length === 0) {
      return [];
    }
    const key = tags[0].tag_key;
    const values = tags.map((item) => item.tag_value);
    const invalidState = props.row.tagInvalidState;
    const invalidValues = props.row.invalidTagValues;

    if (values.includes(TAG_ANY_VALUE)) {
      return [{ text: `${key}: ` }, { invalid: invalidState === 'invalid', text: t('任意值') }];
    }

    const separator = values.length > 1 ? ' in ' : ': ';
    return [
      { text: `${key}${separator}` },
      ...values.map((value, index) => ({
        invalid: invalidState === 'invalid' || (invalidState === 'partial' && invalidValues.includes(value)),
        text: `${value}${index < values.length - 1 ? ', ' : ''}`,
      })),
    ];
  });

  const segments = computed(() =>
    props.row.targetMode === MonitorPolicyModel.TargetMode.TAG ? tagSegments.value : objectSegments.value,
  );

  const statusText = computed(() => {
    if (props.row.targetMode !== MonitorPolicyModel.TargetMode.TAG) {
      return '';
    }
    if (props.row.tagInvalidState === 'partial') {
      return t('部分失效');
    }
    if (props.row.tagInvalidState === 'invalid') {
      return t('已失效');
    }
    return '';
  });

  const statusTooltip = computed(() => {
    if (props.row.tagInvalidState === 'partial') {
      return t('部分标签值已被删除');
    }
    return props.row.invalidTagReason === 'key' ? t('该标签已被删除') : t('标签值均已被删除');
  });
</script>

<style lang="less" scoped>
  .targets-display {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 4px;

    .target-mode-tag {
      flex-shrink: 0;
    }

    .target-condition-text {
      flex-shrink: 0;
      color: #63656e;
      font-size: 12px;
      white-space: nowrap;

      .invalid-value {
        color: #c4c6cc;
        text-decoration: line-through;
      }
    }

    .condition-status-tag {
      flex-shrink: 0;
    }
  }
</style>
