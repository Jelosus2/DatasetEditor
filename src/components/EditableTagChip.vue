<script setup lang="ts">
import { computed, nextTick, ref, watch } from "vue";

import EditIcon from "@/assets/icons/edit.svg";

const props = withDefaults(defineProps<{
    tag: string;
    label?: string;
    selectable?: boolean;
    selected?: boolean;
}>(), {
    selectable: false,
    selected: false
});

const emit = defineEmits<{
    commit: [newTag: string];
    remove: [];
    "toggle-selection": [];
}>();

const editing = ref(false);
const draft = ref(props.tag);
const inputElement = ref<HTMLInputElement | null>(null);

const displayLabel = computed(() => props.label ?? props.tag);

watch(() => props.tag, (tag) => {
    draft.value = tag;
    editing.value = false;
});

async function startEditing() {
    draft.value = props.tag;
    editing.value = true;

    await nextTick();

    inputElement.value?.focus();
    inputElement.value?.select();
}

function commitEditing() {
    if (!editing.value)
        return;

    const newTag = draft.value.trim();
    editing.value = false;

    if (!newTag) {
        emit("remove");
        return;
    }

    if (newTag === props.tag) {
        draft.value = props.tag;
        return;
    }

    emit("commit", newTag);
}

function cancelEditing() {
    draft.value = props.tag;
    editing.value = false;
}

function handleChipClick() {
    if (!editing.value)
        emit("remove");
}

async function handleModifiedClick(event: MouseEvent) {
    if (editing.value)
        return;

    if (event.shiftKey) {
        event.preventDefault();
        event.stopImmediatePropagation();

        await startEditing();
        return;
    }

    if (event.ctrlKey && props.selectable) {
        event.preventDefault();
        event.stopImmediatePropagation();

        emit("toggle-selection");
    }
}

function handleDragStart(event: DragEvent) {
    if (!editing.value)
        return;

    event.preventDefault();
    event.stopPropagation();
}
</script>

<template>
    <div
        class="editable-tag-chip group relative flex h-fit w-fit items-center"
        :class="{
            'ring-2 ring-primary ring-inset': selected
        }"
        :aria-selected="selectable ? selected : undefined"
        @click.capture="handleModifiedClick"
        @click="handleChipClick"
        @dragstart.capture="handleDragStart"
    >
        <slot name="prefix" :editing="editing"></slot>
        <span class="relative block min-w-0">
            <span :class="{ invisible: editing }">
                {{ displayLabel }}
            </span>
            <input
                v-if="editing"
                ref="inputElement"
                v-model="draft"
                class="editable-tag-chip-input absolute inset-0 h-full w-full min-w-0 bg-transparent p-0 outline-none"
                type="text"
                :aria-label="`Edit ${tag}`"
                @click.stop
                @mousedown.stop
                @contextmenu.stop
                @blur="commitEditing"
                @keydown.enter.prevent="commitEditing"
                @keydown.esc.prevent="cancelEditing"
            />
        </span>
        <span
            class="relative h-3.5 w-0 shrink-0 overflow-hidden opacity-0 transition-all duration-150
                group-hover:ml-1 group-hover:w-3.5 group-hover:opacity-100
                group-focus-within:ml-1 group-focus-within:w-3.5 group-focus-within:opacity-100"
        >
            <button
                v-if="!editing"
                class="absolute inset-0 opacity-0 transition-opacity group-hover:opacity-100 focus-visible:opacity-100"
                type="button"
                title="Edit tag"
                :aria-label="`Edit ${tag}`"
                @click.stop="startEditing"
            >
                <EditIcon class="h-full w-full fill-none" />
            </button>
        </span>
        <slot name="suffix" :editing="editing"></slot>
    </div>
</template>

<style scoped>
/*
 * The chip grows to reveal the edit button while it is hovered or focused. Growing must
 * not change the layout, or a chip at the end of a row wraps to the next line, loses the
 * hover, shrinks, jumps back and repeats. So the growth is purely visual:
 *
 * - The expanded chip takes a negative margin equal to its growth, so the space it
 *   occupies in the row stays the same.
 * - The chips after it in the same row are shifted right by that amount with `translate`,
 *   which does not affect wrapping. The last one moves into the empty strip that
 *   `.editable-tag-list` (main.css) reserves on its right edge.
 *
 * "In the same row" is found by comparing vertical positions: the expanded chip publishes
 * its position as a view timeline, and the chips after it read both that timeline and
 * their own. The animations below only turn those positions into numbers (in pixels).
 */
@property --tag-chip-hover-y {
    syntax: "<number>";
    inherits: false;
    initial-value: -100000;
}

@property --tag-chip-focus-y {
    syntax: "<number>";
    inherits: false;
    initial-value: -100000;
}

@property --tag-chip-self-y {
    syntax: "<number>";
    inherits: false;
    initial-value: -200000;
}

@keyframes tag-chip-hover-y {
    from { --tag-chip-hover-y: 0; }
    to { --tag-chip-hover-y: 100000; }
}

@keyframes tag-chip-focus-y {
    from { --tag-chip-focus-y: 0; }
    to { --tag-chip-focus-y: 100000; }
}

@keyframes tag-chip-self-y {
    from { --tag-chip-self-y: 0; }
    to { --tag-chip-self-y: 100000; }
}

.editable-tag-chip {
    /* The edit button's hover width (w-3.5) plus its margin (ml-1). */
    --tag-chip-growth: calc(var(--spacing) * 4.5);
    /* 1 when the given chip is within 4px vertically of this one (same row), else 0. */
    --tag-chip-hover-distance: calc(var(--tag-chip-hover-y) - var(--tag-chip-self-y));
    --tag-chip-focus-distance: calc(var(--tag-chip-focus-y) - var(--tag-chip-self-y));
    --tag-chip-same-row-as-hover: clamp(0, 4 - max(var(--tag-chip-hover-distance), -1 * var(--tag-chip-hover-distance)), 1);
    --tag-chip-same-row-as-focus: clamp(0, 4 - max(var(--tag-chip-focus-distance), -1 * var(--tag-chip-focus-distance)), 1);

    /* Same timing as the edit button's own transition (transition-all duration-150). */
    transition-property: margin-right, translate;
    transition-duration: 150ms;
    transition-timing-function: var(--default-transition-timing-function, cubic-bezier(0.4, 0, 0.2, 1));
    animation-timing-function: linear;
    animation-fill-mode: both;
    animation-range: cover 0px cover 100000px;
}

.editable-tag-chip:focus-within {
    margin-right: calc(-1 * var(--tag-chip-growth));
    view-timeline: --tag-chip-focus block;
}

.editable-tag-chip:focus-within ~ .editable-tag-chip {
    animation-name: tag-chip-focus-y, tag-chip-self-y;
    animation-timeline: --tag-chip-focus, view(block);
    translate: calc(var(--tag-chip-same-row-as-focus) * var(--tag-chip-growth)) 0;
}

@media (hover: hover) {
    .editable-tag-chip:hover {
        margin-right: calc(-1 * var(--tag-chip-growth));
        view-timeline: --tag-chip-hover block;
    }

    .editable-tag-chip:hover:focus-within {
        view-timeline: --tag-chip-hover block, --tag-chip-focus block;
    }

    .editable-tag-chip:hover ~ .editable-tag-chip {
        animation-name: tag-chip-hover-y, tag-chip-self-y;
        animation-timeline: --tag-chip-hover, view(block);
        translate: calc(var(--tag-chip-same-row-as-hover) * var(--tag-chip-growth)) 0;
    }

    /* After both a hovered chip and a different chip being edited. The reserved strip
       holds one chip's growth, so the shift is capped at that. */
    .editable-tag-chip:hover ~ .editable-tag-chip:focus-within ~ .editable-tag-chip,
    .editable-tag-chip:focus-within ~ .editable-tag-chip:hover ~ .editable-tag-chip,
    .editable-tag-chip:hover:focus-within ~ .editable-tag-chip {
        animation-name: tag-chip-hover-y, tag-chip-focus-y, tag-chip-self-y;
        animation-timeline: --tag-chip-hover, --tag-chip-focus, view(block);
        translate: calc(min(1, var(--tag-chip-same-row-as-hover) + var(--tag-chip-same-row-as-focus)) * var(--tag-chip-growth)) 0;
    }
}

.editable-tag-chip-input {
    border: 0;
    box-sizing: border-box;
    color: inherit;
    cursor: text;
    font: inherit;
    line-height: inherit;
}
</style>
