<template>
	<div class="flex w-full flex-col">
		<slot />
		<div class="mt-1 ml-1 flex items-center gap-1.5" v-if="fieldError && isFieldTouched">
			<Icon name="lucide:message-circle-warning" class="h-3 w-3 text-red-400" />
			<span :id="errorId" class="text-sm font-medium text-red-400">
				{{ fieldError }}
			</span>
		</div>
	</div>
</template>

<script setup lang="ts">
const { name } = defineProps<{
	name: string
}>()

// Provide the name to child components (Input, Textarea)
provide('fieldName', name)

const formContext = inject<any>('formContext')

const fieldError = computed(() => {
	return formContext?.validationErrors.value[name]?.[0]
})

const isFieldTouched = computed(() => {
	return formContext?.touchedFields.value[name]
})

const errorId = computed(() => `error-${name}`)
</script>

<!-- No style block needed, all handled by Tailwind -->
