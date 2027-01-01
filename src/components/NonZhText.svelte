<script lang="ts">
interface Props {
    text: string;
}

const { text }: Props = $props();
</script>

<span>{text}</span>

<style scoped>
    span {
        display: inline-block;
        padding-inline: var(--zhongwen-block-character-padding, 1px);
    }
</style>
