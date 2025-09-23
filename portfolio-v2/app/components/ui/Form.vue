<template>
	<form class="form-box-double flex flex-col space-y-2 p-8" @submit.prevent="onSubmit">
		<slot />
	</form>
</template>

<script setup lang="ts">
import type { ZodObject, ZodRawShape } from 'zod'
import { ZodError, z } from 'zod'

const { state, schema } = defineProps<{
	state: any
	schema: ZodObject<ZodRawShape> // Adjusted type for ZodObject
}>()

const emit = defineEmits(['submit'])

const validationErrors = ref<Record<string, string[] | undefined>>({})
const touchedFields = ref<Record<string, boolean>>({})

const setTouched = (fieldName: string, isTouched: boolean) => {
	touchedFields.value[fieldName] = isTouched
}

const clearFieldError = (fieldName: string) => {
	if (validationErrors.value[fieldName]) {
		const newErrors = { ...validationErrors.value }
		newErrors[fieldName] = undefined
		validationErrors.value = newErrors
	}
}

const validateField = async (fieldName: string) => {
	touchedFields.value[fieldName] = true // Mark as touched when validation is triggered
	// const fieldSchema = schema.shape[fieldName]
	// if (!fieldSchema) return // Field not in schema

	try {
		await schema.parseAsync(state)
		clearFieldError(fieldName)
	} catch (error) {
		if (error instanceof ZodError) {
			console.log('➤ ~ validateField ~ error:', error.issues)

			validationErrors.value = {
				...validationErrors.value,
				[fieldName]: error.issues
					.filter((e: z.core.$ZodIssue) => e.path[0] === fieldName)
					.map((e) => e.message),
			}
		}
	}
}

const validateForm = async () => {
	// Mark all fields defined in the schema as touched
	Object.keys(schema).forEach((key) => {
		touchedFields.value[key] = true
	})

	const result = await schema.safeParseAsync(state)
	if (!result.success) {
		validationErrors.value = z.flattenError(result.error).fieldErrors as Record<
			string,
			string[] | undefined
		>
		return false
	}
	validationErrors.value = {}
	return true
}

provide('formContext', {
	validationErrors,
	touchedFields,
	setTouched,
	validateField,
	clearFieldError,
	formState: toRef(() => state), // Provide reactive state
	schema: toRef(() => schema), // Provide reactive schema
})

// Optional: Watch for state changes to validate if touched
// watch(
// 	() => state,
// 	async (newState, oldState) => {
// 		for (const key in newState) {
// 			if (newState[key] !== oldState?.[key] && touchedFields.value[key]) {
// 				await validateField(key)
// 			}
// 		}
// 	},
// 	{ deep: true }
// )

const onSubmit = async () => {
	const isValid = await validateForm()
	if (isValid) {
		emit('submit', state)
	}
}

defineExpose({
	validateForm,
	resetForm: () => {
		validationErrors.value = {}
		touchedFields.value = {}
	},
	setErrors: (errors: Record<string, string[] | undefined>) => {
		validationErrors.value = errors
		Object.keys(errors).forEach((key) => (touchedFields.value[key] = true))
	},
})
</script>

<style>
.form-box-single {
	background:
		linear-gradient(var(--color-primary-900), var(--color-primary-900)) padding-box,
		linear-gradient(215deg, var(--color-primary-800), transparent 35%) border-box;
	border: 4px solid transparent;
	border-radius: 12px;
}

.form-box-double {
	background:
		linear-gradient(var(--color-primary-900), var(--color-primary-900)) padding-box,
		linear-gradient(
				155deg,
				var(--color-primary-800),
				transparent 35%,
				transparent 75%,
				var(--color-primary-800)
			)
			border-box;
	border: 4px solid transparent;
	border-radius: 12px;
}
</style>
